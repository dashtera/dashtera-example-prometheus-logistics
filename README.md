# Prometheus vehicle telemetry dashboard with synced video

A Dashtera example: vehicle bus telemetry from a real recorded drive, stored in Prometheus and shown next to the
front camera video, time-aligned to within 1 ms. The drive is an Audi Q7 through the Gaimersheim (Germany) industrial
and logistics park, from the A2D2 dataset: 18 signals at 5–200 Hz, including speed, brake pressure, steering angle,
acceleration, yaw rate and GPS.

https://github.com/user-attachments/assets/45e3d2c0-68f2-4b12-8369-5bf16538beb4

This repository runs Prometheus with the data on your own machine with Docker Compose, and connects it to
[Dashtera](https://dashtera.com/) through the Dashtera gateway. Then build your own dashboard from it. Above is the
one we built.

## Requirements

- A Dashtera account. You can use the free trial for this: [start at dashtera.com](https://dashtera.com/).
- Docker (Docker Desktop on Windows and macOS, Docker Engine on Linux).

## Get the data into Dashtera

1. **Clone this repository:**

   ```sh
   git clone https://github.com/dashtera/dashtera-example-prometheus-logistics.git
   cd dashtera-example-prometheus-logistics
   ```

2. **Create a gateway** as described in the [Dashtera documentation](https://docs.dashtera.com/), and put its
   Gateway ID and Secret Key in `gateway/config/config.toml`.
3. **Start everything:**

   ```sh
   docker compose up -d
   ```

   The first start imports the drive into Prometheus. The gateway then connects to Dashtera, and a connection named
   **A2D2 drive (Prometheus)** appears under your gateway.

4. **Upload the video** `data/video/frontcenter.mp4` to your project as a file data source.

Prometheus is also on http://localhost:9090 if you want to try queries in its own UI.

To stop: `docker compose down`. To delete the imported data too: `docker compose down -v`.

## The data

The drive runs from **2018-08-10 13:06:54.722 to 13:15:37.655 UTC** (522.9 s). Samples are stored at their real
recording time. The first sample is at the first video frame, so video time is sample time minus the start.

All series have the labels `vehicle_id="a2d2-q7-01"`, `site="gaimersheim"` and `dataset="a2d2"`.

| Metric                                                          | Labels                                                   | Unit                      | Rate   |
| --------------------------------------------------------------- | -------------------------------------------------------- | ------------------------- | ------ |
| `vehicle_speed_kilometers_per_hour`                             |                                                          | km/h                      | 50 Hz  |
| `vehicle_brake_pressure_bar`                                    |                                                          | bar                       | 100 Hz |
| `vehicle_accelerator_pedal_percent`                             |                                                          | %                         | 100 Hz |
| `vehicle_steering_wheel_angle_degrees`                          |                                                          | ° (+ = left)              | 100 Hz |
| `vehicle_pitch_degrees`, `vehicle_roll_degrees`                 |                                                          | °                         | 100 Hz |
| `vehicle_acceleration_meters_per_second_squared`                | `axis` = x, y, z                                         | m/s² (z includes gravity) | 200 Hz |
| `vehicle_angular_velocity_degrees_per_second`                   | `axis` = x, y, z                                         | °/s (z = yaw rate)        | 200 Hz |
| `vehicle_wheel_distance_pulses`                                 | `wheel` = front_left, front_right, rear_left, rear_right | raw wrapping counter      | 50 Hz  |
| `vehicle_gps_latitude_degrees`, `vehicle_gps_longitude_degrees` |                                                          | ° (WGS84)                 | 5 Hz   |

Video: `data/video/frontcenter.mp4`, 1280×806 H.264, 30 fps, 522.9 s.

## Starter queries

Add a dataset from the **A2D2 drive (Prometheus)** connection with query type **Historical query**. In a chart, map
X to `time` and Y to `value`.

Speed for the whole drive:

```promql
vehicle_speed_kilometers_per_hour[524s] @ 1533906938
```

Brake pressure, 10 Hz:

```promql
vehicle_brake_pressure_bar[524s:100ms] @ 1533906938
```

Lateral acceleration in g, 10 Hz:

```promql
(vehicle_acceleration_meters_per_second_squared{axis="y"} / 9.81)[524s:100ms] @ 1533906938
```

## How we built ours

**Pinning the query time.** A historical query is evaluated at the current time, and this drive is from 2018. The
`@ 1533906938` modifier evaluates the query at the end of the drive, and `[524s]` covers the whole drive back from
there.

**Staying under the row limit.** A query returns at most 50,000 rows. Speed at 50 Hz fits (26,000 rows). The 100 Hz
and 200 Hz signals don't, so we resample them with a subquery step: `[524s:100ms]` gives 10 Hz.

**One dataset per series.** A query that returns several series returns them interleaved in the same columns, so every
line in our charts has its own dataset filtered with labels, for example `{axis="z"}`.

**Our datasets:**

| Dataset                | Query                                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| Speed                  | `vehicle_speed_kilometers_per_hour[524s] @ 1533906938`                                                    |
| Brake pressure         | `vehicle_brake_pressure_bar[524s:100ms] @ 1533906938`                                                     |
| Accelerator pedal      | `vehicle_accelerator_pedal_percent[524s:100ms] @ 1533906938`                                              |
| Steering wheel angle   | `vehicle_steering_wheel_angle_degrees[524s:100ms] @ 1533906938`                                           |
| Lateral acceleration   | `(vehicle_acceleration_meters_per_second_squared{axis="y"} / 9.81)[524s:100ms] @ 1533906938`              |
| Yaw rate               | `vehicle_angular_velocity_degrees_per_second{axis="z"}[524s:100ms] @ 1533906938`                          |
| Vertical vibration RMS | `stddev_over_time(vehicle_acceleration_meters_per_second_squared{axis="z"}[1s])[524s:500ms] @ 1533906938` |
| GPS latitude           | `vehicle_gps_latitude_degrees[524s] @ 1533906938`                                                         |
| GPS longitude          | `vehicle_gps_longitude_degrees[524s] @ 1533906938`                                                        |

**Panels:**

- **Video panel** with the uploaded `frontcenter.mp4`. Dashtera lines up the video's start with the earliest
  timestamp in the project, which is the first frame of the drive.
- **Line charts** for speed, steering wheel angle and vertical vibration RMS. Brake pressure and accelerator pedal share
  one chart with a bar axis on the left and a % axis on the right. Lateral acceleration and yaw rate do the same.
- **Map panel** with the GPS track: a scatter series with latitude from the GPS latitude dataset and longitude from the
  GPS longitude dataset, and a marker that follows playback.
- **Text panel** with what the data is and its attribution.

**Playback.** In Playback configuration, Dashtera automatically sets the playback duration to match that of the video, with autoplay and
loop. The video, the charts and the map marker follow the same clock.

**Cursor Syncing.** With cursor syncing on and every dataset's `time` column as the sync column, hovering over any chart
moves the cursors on the other charts and the map, and seeks the video to that moment.

## Ideas for your own version

**Vibration analysis with FFT.** Load 30 s of raw 200 Hz vertical acceleration, and run it through Dashtera's FFT
function (sampling rate 200 Hz). That gives the frequency spectrum of what the road does to the car body. Set
Segments above 1 and the FFT becomes a spectrogram, which you can show as a heatmap of how the spectrum changes over
the drive.

```promql
vehicle_acceleration_meters_per_second_squared{axis="z"}[30s] @ 1533906600
```

**3D drive trail.** Plot longitude, latitude and speed in a 3D chart: the route as a ribbon whose height is the speed.
Give all three datasets the same subquery step, so their rows line up:

```promql
vehicle_gps_longitude_degrees[524s:200ms] @ 1533906938
```

```promql
vehicle_gps_latitude_degrees[524s:200ms] @ 1533906938
```

```promql
vehicle_speed_kilometers_per_hour[524s:200ms] @ 1533906938
```

**g-g diagram.** A scatter chart of lateral (`axis="y"`) against longitudinal (`axis="x"`) acceleration, both at
`[524s:100ms]`, shows how hard the car corners, brakes and accelerates.

**Functions instead of PromQL.** Dashtera's functions work on any dataset:

- **Diff** on `vehicle_wheel_distance_pulses` gives each wheel's speed. The differences between left and right wheels
  show the curves.
- **Correlation** between steering wheel angle and yaw rate shows how the car responds to steering.
- **Simple Moving Average** or **Exponential Moving Average** smooths the pedal and brake signals.
- **Percentile** and **Standard Deviation** summarise the drive in numeric panels: for example the 95th percentile of
  lateral g.

**Statistical charts.** A distribution of speed or lateral g over the whole drive.

**Gauges and numeric panels.** Show current speed, brake pressure and steering angle next to the video.

## Troubleshooting

- **The connection doesn't appear.** Check the gateway log with `docker compose logs gateway`, and see the gateway
  troubleshooting in the [Dashtera documentation](https://docs.dashtera.com/).
- **A query returns nothing.** Check that the query has the `@ 1533906938` modifier.

## Licence

- The data and the video come from **A2D2: Audi Autonomous Driving Dataset, Audi AG, CC BY-ND 4.0,
  https://www.a2d2.audi** (`data/LICENSE-A2D2.txt`). Credit it with that line wherever you show the data or the
  video, and don't modify the video. Audi is credited as the source and is not involved in this example.
- Everything else in this repository: MIT (`LICENSE`).
