### Install the Flightmare library [flightlib](https://github.com/uzh-rpg/flightmare/tree/master/flightlib)
To run the reinforcement learning example, you have to first install flightmare library 
please follow the guide of [Install with pip](https://github.com/uzh-rpg/flightmare/wiki/Install-with-pip).

### Install the Flightmare RL baselines [flightrl](https://github.com/uzh-rpg/flightmare/tree/master/flightrl)
```bash
conda activate ENVNAME
cd /path/to/flightmare/flightrl
```

### Train neural network controller using PPO
```bash
cd examples
python3 run_drone_control.py --train 1
```

### Test a pre-trained neural network controller
```bash
cd examples
python3 run_drone_control.py --train 0
```


