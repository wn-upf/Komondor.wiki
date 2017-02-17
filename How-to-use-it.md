Komondor includes different ways of introducing information to generate WLANs, as well as to run several simulations with different inputs.

# Inputs

The general information (which is shared between all the elements in the network) is introduced through the /input/input_system_conf.csv file. The information to be introduced in this file is:

um_channels	basic_channel_bandwidth[Mbps]	pdf_backoff	pdf_tx_time	packet_length	ack_length	num_packets_aggregated	path_loss_model	wavelength	noise_level[dBm]	cochannel_model	collisions_model	SIFS [us]

| Field         | Type | Description  |
| ------------- |:----:| ------------:|
| num_channels                | int | Maximum number of channels allowed |
| basic_channel_bandwidth     | int |   Width of a single channel in MHz |
| pdf_backoff                 | int |   Index of the Probability Density Function to be used to generate the Backoff |
| basic_channel_bandwidth     | int |   Width of a single channel in MHz |
| basic_channel_bandwidth     | int |   Width of a single channel in MHz |
| basic_channel_bandwidth     | int |   Width of a single channel in MHz |
| basic_channel_bandwidth     | int |   Width of a single channel in MHz |

* Number of channels: maximum number of channels allowed
* Basic channel bandwidth: the width of a single channel in MHz
* PDF Backoff: the index of the Probability Density Function to be used to generate the Backoff
* PDF Transmission time: the index of the the Probability Density Function to be used to generate the duration of a transmission (in case of using the theoretical approach)
* Packet length: length of data packets
* ACK length: length of the ACK packets
* Number of aggregated packets: number of data packets to be aggregated during a single transmission
* Path loss mode: index of the path-loss model
* Wavelength: 
* Noise level: constant noise level in dBm
* Co-channel model: index of the co-channel interferences model to be used
* Collisions model: index of the collisions model
* SIFS: duration of the SIFS interval in microseconds

* Congestion Window (CW): 
* Logs flag: flag to generate logs (1) or not (0)

In order to generate WLANs, Komondor provides two different approaches: the first one (a.k.a. Full-mode) allows introducing the location of each device in the network, while the second one (a.k.a Partial-mode) generates Stations (STAs) randomly according to Access Points (APs) locations and minimum/maximum number of associated STAs allowed.

## Full-mode

Komondor automatically triggers the Full-mode for generating the network if the name of the input file is "input_nodes_conf.csv", which must be located at the /input folder.

node_code	node_type	wlan_code	destination_id	x(m)	y(m)	z(m)	primary_channel	min_channel_allowed	max_channel_allowed	CW	tpc_min(dBm)	tpc_default(dBm)	tpc_max(dBm)	cca_min(dBm)	cca_default(dBm)	cca_max(dBm)	tx_antenna_gain	rx_antenna_gain	channel_bonding_model	modulation_default
node_id: id of the node
primary_channel
min_channel_allowed	
max_channel_allowed	
tpc_default(dBm)	
cca_default(dBm)	
x(m)	
y(m)	
z(m)	
tx_antenna_gain	
rx_antenna_gain	
channel_bonding_model	
destination_id	
transmitting_flag

## Partial-mode

Similarly to the Full-mode, Partial-mode is triggered when the input file is named "input_aps_conf.csv", which must also be located at the /input folder.

* wlan_code:
* AP_x [m]
* AP_y [m]
* AP_z [m]
* min_sta_number	
* max_sta_number
* max_distance_sta
* primary_channel
* min_channel_allowed	
* max_channel_allowed
* CW: the Congestion Window for the Backoff generation to simulate the behaviour of the CSMA/CA protocol``
* tpc_min(dBm)
* tpc_default(dBm)
* tpc_max(dBm)
* cca_min(dBm)
* cca_default(dBm)
* cca_max(dBm)
* tx_antenna_gain
* rx_antenna_gain
* channel_bonding_model	
* modulation_default

# Outputs
* 

# Compilation and execution

To build 