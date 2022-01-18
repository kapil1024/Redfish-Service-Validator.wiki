Welcome to the Redfish-Service-Validator wiki!

## Basic steps:

### Install python3 and pip3
```
sudo apt update -y
sudo apt install python3 python3-pip -y
```

### Clone the repo
```
git clone git@github.com:DMTF/Redfish-Service-Validator.git redval
cd redval
```

### Install required python packages
```
pip3 install -r requirements.txt
pip3 --version
```

### Create necessary directory structure
```
mkdir logs SchemaFiles
```

### Update config file
```
cat <<"EOF" >config/myredval.ini
[Tool]
Version = 2
Copyright = Redfish DMTF (c) 2021
verbose =

[Host]
ip = https://127.0.0.1:2443
username = root
password = 0penBmc
description = MySystem
forceauth = True
authtype = Basic
token =

[Validator]
payload = tree /redfish/v1/Managers/bmc/HostInterfaces
logdir = ./logs
oemcheck = True
debugging = False
schema_directory = ./SchemaFiles/metadata
EOF
```
We can modify "payload" attribute under Validator section to test different redfish URLs:
1. "payload = single /redfish/v1/Managers/bmc/HostInterfaces"
2. "payload = "
3. "payload = tree /redfish/v1/Systems"


### Run the tool
```
python3 RedfishServiceValidator.py -c config/myredval.ini
```

### Notes:
I am running openbmc (romulus machine) on qemu and redfish service can be accessed at address localhost:2443 from host system.
More info at https://github.com/openbmc/docs/blob/master/development/dev-environment.md
