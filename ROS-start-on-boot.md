
#### Add espeleo to dialout to prevent connection problems with the USB Arduino
```
sudo adduser $USER dialout
```

#### Define robot hostname
```
sudo vim /etc/hostname
    espeleo-robo
```

#### Create a file to set the environment variables for ROS framework
- such as hostname and master URI
```
sudo mkdir -p /etc/itv
sudo ln -s $(rospack find espeleo_bringup)/service_files/itv_env.sh /etc/itv/env.sh
sudo vim /etc/itv/env.sh

	#!/bin/sh
	export ROS_HOSTNAME=$(hostname).local
	export ROS_MASTER_URI=http://$ROS_HOSTNAME:11311

sudo chmod 755 /etc/itv/env.sh
```

#### Create the roscore service and enable it to start at boot
```
sudo cp $(rospack find espeleo_bringup)/service_files/roscore.service /etc/systemd/system/
sudo vim /etc/systemd/system/roscore.service
	[Unit]
	After=NetworkManager.service time-sync.target
	[Service]
	Type=forking
	User=espeleo
	# Start roscore as a fork and then wait for the tcp port to be opened
	# ----------------------------------------------------------------
	# Source all the environment variables, start roscore in a fork
	# Since the service type is forking, systemd doesn't mark it as
	# 'started' until the original process exits, so we have the 
	# non-forked shell wait until it can connect to the tcp opened by
	# roscore, and then exit, preventing conflicts with dependant services
	ExecStart=/bin/sh -c ". /opt/ros/kinetic/setup.sh; . /etc/itv/env.sh; roscore & while ! echo exit | nc localhost 11311 > /dev/null; do sleep 1; done"
	[Install]
	WantedBy=multi-user.target
sudo systemctl enable roscore.service
```

#### Create the service to start the CAN0 interface
```
sudo cp $(rospack find espeleo_bringup)/service_files/can0_bringup.service /etc/systemd/system/
sudo vim /etc/systemd/system/can0_bringup.service
	[Unit]
	Description=Setup SocketCAN interface can0
	After=multi-user.target roscore
	[Service]
	Type=oneshot
	RemainAfterExit=yes
	ExecStart=/bin/bash -c "source /opt/ros/kinetic/setup.bash; source /etc/itv/env.sh; source /home/espeleo/catkin_ws/devel/setup.bash; bash $(rospack find espeleo_bringup)/service_files/restart_can_socket.sh;"
	ExecStop=/bin/bash -c "source /opt/ros/kinetic/setup.bash; source /etc/itv/env.sh; source /home/espeleo/catkin_ws/devel/setup.bash; bash $(rospack find espeleo_bringup)/service_files/stop_can_socket.sh;"
	[Install]
	WantedBy=multi-user.target

sudo systemctl enable can0_bringup.service
```

#### Create the espeleo service to start all required nodes for the robot
```
sudo cp $(rospack find espeleo_bringup)/service_files/espeleo_ros.service /etc/systemd/system/
sudo vim /etc/systemd/system/espeleo_ros.service
	[Unit]
	Requires=roscore.service
	PartOf=roscore.service
	After=NetworkManager.service time-sync.target roscore.service
	[Service]
	Type=simple
	User=espeleo
	ExecStart=/usr/sbin/espeleo_ros_start
	[Install]
	WantedBy=multi-user.target

sudo systemctl enable espeleo_ros.service
```
#### Configure the espeleo start script with LOG file and ROS nodes
```
sudo ln -s $(rospack find espeleo_bringup)/service_files/espeleo_ros_start /usr/sbin/espeleo_ros_start
sudo vim /usr/sbin/espeleo_ros_start
	#!/bin/bash

	function log() {
	  logger -s -p user.$1 ${@:2}
	}

	log info "espeleo_ros: Using workspace setup file /home/espeleo/catkin_ws/devel/setup.bash"
	source /home/espeleo/catkin_ws/devel/setup.bash

	log_path="/tmp"
	if [[ ! -d $log_path ]]; then
	  CREATED_LOGDIR=true
	  trap 'CREATED_LOGDIR=false' ERR
	    log warn "espeleo_ros: The log directory you specified \"$log_path\" does not exist. Attempting to create."
	    mkdir -p $log_path 2>/dev/null
	    chown espeleo:espeleo $log_path 2>/dev/null
	    chmod ug+wr $log_path 2>/dev/null
	  trap - ERR
	  # if log_path could not be created, default to tmp
	  if [[ $CREATED_LOGDIR == false ]]; then
	    log warn "espeleo_ros: The log directory you specified \"$log_path\" cannot be created. Defaulting to \"/tmp\"!"
	    log_path="/tmp"
	  fi
	fi

	source /etc/itv/env.sh
	log info "espeleo_ros: Launching ROS_HOSTNAME=$ROS_HOSTNAME, ROS_IP=$ROS_IP, ROS_MASTER_URI=$ROS_MASTER_URI, ROS_LOG_DIR=$log_path"

	# Punch it.
	export ROS_HOME=$(echo ~espeleo)/.ros
	export ROS_LOG_DIR=$log_path
	roslaunch espeleo_bringup core.launch &
	PID=$!

	log info "espeleo_ros: Started roslaunch as background process, PID $PID, ROS_LOG_DIR=$ROS_LOG_DIR"
	echo "$PID" > $log_path/espeleo_ros.pid
	wait "$PID"

sudo chmod 755 /usr/sbin/espeleo_ros_start
```
#### Edit /etc/hosts with ROS_MASTER_URI IP
```
espeleo_ip    espeleo-robo
espeleo_ip    espeleo-robo.local

example:
192.168.1.4    espeleo-robo
192.168.1.4    espeleo-robo.local
```