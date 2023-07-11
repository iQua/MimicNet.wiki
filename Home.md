Welcome to the MimicNet wiki!

###Ground Truth (Simulation) data: mimic_elwin/MimicNet/data/sw2_sv4_l0.70_L100e6_s0_qDropTailQueue_vTCPNewReno_S20_mimic_tcp. 

mimic_elwin/simulate/simuate_tcp/results/sw2_sv4_l0.70_L100e6_s0_qDropTailQueue_vTCPNewReno_S3.5_tcp

Mimicnet prediction: mimic_elwin/MimicNet/simulate/simulate_mimic_tcp/results/sw2_sv4_l0.70_L100e6_s0_qDropTailQueue_vTCPNewReno_S3.5_mimic_tcp

### FCT 

Ground Truth: mimic_elwin/MimicNet/data/sw2_sv4_l0.70_L100e6_s0_qDropTailQueue_vTCPNewReno_S20_tcp/fct_c{2|4|8}.dat

Mimicnet prediction: mimic_elwin/MimicNet/simulate/simulate_mimic_tcp/results/sw2_sv4_l0.70_L100e6_s0_qDropTailQueue_vTCPNewReno_S3.5_mimic_tcp/fct_c2.dat

### Training Settings

* simulation length = 3.5
* Queue = drop tail queue
* TCPvar= tcpnewreno
* Clusters = 2
* Servers = 4
* Degree = 2
* Load = 0.70
* Mimic_type = lstm
* Link speed =100e6


### How to compare ground truth vs mimicnet RTT
https://github.com/eniac/MimicNet/issues/5

Assume you already have run steps 1-4.

1. Generate ground truth data. in simulate/simulate_{variant} run `./run.sh RecordAll` with same config as mimicnet. This will generate data inside of result/sw...
1. Run sudo prepare/parse_pdmps.sh {directory} {num_clusters} on each directory (ground truth and mimicnet). example: sudo prepare/parse_pdmps.sh simulate/simulate_tcp/sw... 2
1. 


