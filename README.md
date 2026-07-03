Initial test for singularity and robometer installation (no client/server, just local inference)
```
sudo singularity build robometer_container.sif robometer_container.def

singularity exec --nv --pwd /opt/robometer robometer_container.sif uv run python scripts/example_inference_local.py --model-path robometer/Robometer-4B --video scripts/example_videos/soar_put_green_stick_in_brown_bowl.mp4 --task "put green stick in brown bowl"
```

then run these scripts to test the server / client communication.
The server should stay the same for the real evaluations, but the client will be integrated into RLinf.

server:
```
singularity exec --nv --pwd /opt/robometer robometer_container.sif uv run python robometer/evals/eval_server.py \
server_url=127.0.0.1 \
server_port=5000
```
client:
```
singularity exec --nv --pwd /opt/robometer robometer_container.sif uv run python scripts/example_inference.py \
--eval-server-url http://127.0.0.1:5000 \
--video scripts/example_videos/soar_put_green_stick_in_brown_bowl.mp4 \
--task "Put green stick in brown bowl" \
--fps 3
```