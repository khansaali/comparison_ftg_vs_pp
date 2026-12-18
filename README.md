# Pure Pursuit vs. Follow-the-Gap for Autonomous Racing

[![ROS 2](https://img.shields.io/badge/ROS-2-blue)](https://www.ros.org/)
[![Python](https://img.shields.io/badge/Python-3-yellow)](https://www.python.org/)
[![Research](https://img.shields.io/badge/Focus-Autonomous%20Navigation-green)](https://github.com/khansaali/comparison_ftg_vs_pp)

A simulation-based experimental comparison of **Pure Pursuit (PP), Classic Follow-the-Gap (FTG), and Follow-the-Gap with Disparity Extension (FTG-Disparity)** for autonomous racing vehicles.

This project investigates how controller design and commanded speed influence lap completion, lap time, obstacle clearance, and collision performance on the Levine racetrack.

## Overview

Autonomous racing requires a balance between speed, stability, and safe navigation. A controller that performs well at lower speeds may become unreliable as the vehicle approaches its dynamic limits.

This project evaluates three LiDAR-based or geometric navigation approaches in a common simulation environment to investigate their performance under different commanded speeds.

### Controllers

- **Pure Pursuit (PP):** A geometric path-tracking controller that computes steering based on a lookahead point.
- **Classic Follow-the-Gap (FTG):** A reactive LiDAR-based navigation method that identifies free space and selects a steering direction.
- **Follow-the-Gap with Disparity Extension (FTG-Disparity):** A modified FTG approach incorporating disparity-based processing to account for obstacle boundaries and improve navigation behavior.

## Research Objectives

- Compare lap completion success across different controllers and speeds.
- Evaluate the relationship between commanded speed and lap time.
- Investigate minimum obstacle clearance and collision behavior.
- Identify operating speeds where controller performance begins to deteriorate.
- Examine the limitations of reactive navigation compared with geometric path tracking.

## Experimental Environment

| Parameter | Description |
|---|---|
| Simulator | F1TENTH Gym ROS |
| Track | Levine racetrack |
| Middleware | ROS 2 |
| Vehicle | F1TENTH autonomous racing vehicle |
| Controllers | Pure Pursuit, Classic FTG, FTG-Disparity |
| Evaluation | Repeated simulation trials |
| Target progress | 4 laps |
| Primary metrics | Success rate, lap time, clearance, collisions |

## Experimental Results

The following results are obtained from the experimental runs currently included in the repository.

### Pure Pursuit

| Speed (m/s) | Runs | Successful | Success Rate | Lap Time (s) | Min Clearance (m) |
|---|---:|---:|---:|---:|---:|
| 2.0 | 5 | 5 | 100% | 33.62 | 0.53 |
| 3.0 | 5 | 5 | 100% | 22.43 | 0.47 |
| 4.0 | 5 | 3 | 60% | 16.83 | 0.41 |
| 5.0 | 5 | 4 | 80% | 13.56 | 0.34 |
| 6.0 | 5 | 5 | 100% | 11.40 | 0.21 |
| 6.5 | 2 | 0 | 0% | — | — |
| 7.0 | 2 | 0 | 0% | — | — |

### Follow-the-Gap

| Variant | Speed (m/s) | Runs | Successful | Success Rate | Lap Time (s) |
|---|---:|---:|---:|---:|---:|
| Classic | 2.0 | 3 | 0 | 0% | — |
| Classic | 3.0 | 3 | 0 | 0% | — |
| Disparity | 2.0 | 5 | 2 | 40% | 35.96 |
| Disparity | 3.0 | 5 | 5 | 100% | 25.69 |
| Disparity | 3.5 | 10 | 7 | 70% | 22.52 |
| Disparity | 4.0 | 3 | 0 | 0% | — |

*Lap times are calculated from completed runs, excluding the initial standing-start lap. The success criterion is four laps of progress.*

For the complete experimental results, see [paper_tables.md](paper_tables.md).

## Results Visualization

### Success Rate

![Success Rate](fig_success.png)

### Lap Time

![Lap Time](fig_lap_time.png)

### Minimum Clearance

![Minimum Clearance](fig_clearance.png)

## Key Observations

- Pure Pursuit demonstrated reliable completion at several tested speeds, including 6.0 m/s, with a mean lap time of 11.40 seconds.
- Pure Pursuit performance was not monotonically reliable at every speed; the 4.0 and 5.0 m/s conditions had incomplete runs.
- Classic FTG did not achieve the four-lap success criterion in the tested 2.0 and 3.0 m/s conditions.
- FTG-Disparity achieved 100% success at 3.0 m/s across five runs.
- FTG-Disparity performance deteriorated at higher tested speeds, with 70% success at 3.5 m/s and no successful runs at 4.0 m/s in the current sample.
- The results suggest that controller performance depends on both algorithm design and operating speed.

These observations are specific to the tested simulation, vehicle configuration, track, and parameter settings. Further experiments are needed before generalizing to other tracks or physical vehicles.

## Repository Structure

```text
comparison_ftg_vs_pp/
├── ftg/                  # Follow-the-Gap controller
├── pp/                   # Pure Pursuit controller
├── paper_analysis        # Experimental analysis script
├── paper_tables.md       # Results summary
├── fig_success.png       # Success rate plot
├── fig_lap_time.png      # Lap time plot
├── fig_clearance.png     # Clearance plot
├── progress.csv          # Recorded progress data
├── sh_file               # Experiment launcher
└── README.md
```

## Analysis Script

The analysis script processes experimental CSV files and generates summary tables and figures.

### Dependencies

```bash
pip install matplotlib
```

Python standard libraries used include:

- `argparse`
- `csv`
- `glob`
- `math`
- `os`
- `re`
- `statistics`

### Run Analysis

```bash
python3 paper_analysis --dir ./results_paper --laps 4
```

Or use the default directory configured in the script:

```bash
python3 paper_analysis
```

The script generates:

- `paper_tables.md`
- `fig_success.png`
- `fig_lap_time.png`
- `fig_clearance.png`

## Experimental Data Format

Run labels follow the format:

```text
pp_v6.0_r1
ftgc_v3.0_r1
ftgd_v3.0_r1
```

Where:

- `pp` = Pure Pursuit
- `ftgc` = Classic Follow-the-Gap
- `ftgd` = Follow-the-Gap with Disparity Extension
- `vX.X` = Commanded speed
- `rN` = Repetition number

The analysis script reads per-run metric CSV files and a `progress.csv` file to determine run completion and calculate performance statistics.

## Reproducibility

The repository includes controller implementations, experiment scripts, recorded progress data, and an analysis pipeline to support reproducibility and further investigation.

For rigorous controller comparisons, identical track conditions, vehicle parameters, and evaluation criteria should be maintained across methods.

## Research Applications

This project provides a foundation for further investigation into:

- Reactive vs. geometric navigation strategies
- Autonomous racing controller robustness
- Speed-dependent navigation performance
- LiDAR-based local planning
- Controller parameter optimization
- Safety and performance trade-offs in autonomous vehicles

## Author

**Khansa Ali**

MSc Electrical Engineering | Robotics | Autonomous Systems

GitHub: [@khansaali](https://github.com/khansaali)

## Citation

If you use this repository in your research, please cite the repository using its citation metadata:

[ Citation.cff](Citation.cff)

## License

Please refer to the repository license for terms of use.

---

*This repository accompanies ongoing research into autonomous vehicle navigation and controller performance evaluation.*
