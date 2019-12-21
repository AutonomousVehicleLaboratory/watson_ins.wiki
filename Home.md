Welcome to the watson_ins wiki!

This is just a place to dump miscellaneous notes for now.

## Validating the package

See: [prerelease_jobs.rst](https://github.com/ros-infrastructure/ros_buildfarm/blob/4b165ae88a0a1df07548e8c899468d7a10cbeae0/doc/jobs/prerelease_jobs.rst) for pre-reqs

The command we use, adapted for our package, is:
```
generate_prerelease_script.py https://raw.githubusercontent.com/ros-infrastructure/ros_buildfarm_config/production/index.yaml kinetic default ubuntu xenial amd64 --custom-repo watson_ins:git:https://github.com/AutonomousVehicleLaboratory/watson_ins.git:master --output-dir /tmp/prerelease_job
```