# Residual TD3 Benchmark

See the repository README for the final V4 model configuration,
evaluation procedures, and results.

With Gazebo running and the Python environment activated,
the complete paired evaluation suite can be run using:

    bash rl_nav/run_benchmarks.sh

The evaluation consists of 100 episodes:

- Waypoint: 60 episodes across three current magnitudes.
- Wayfinding: 20 episodes at 1.2 m/s.
- Station keeping: 20 episodes at 1.2 m/s.

Both controllers use the same scenario seeds.

New results are saved to validation/v4_reproduction/.

Published evaluation results:

- validation/v4_final/ : Original 80-episode evaluation.
- validation/v4_final_100/ : Final 100-episode evaluation.

To regenerate the published evaluation figures:

    python -m rl_nav.plot_evaluation_extended

Simulation results may vary between runs despite identical seeds.
