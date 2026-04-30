# PC2 终端 1：双手 Inspire
ssh unitree@192.168.123.164
cd /home/unitree/g1_teleop_dual_clean/dfx_inspire_service/build

export PC2_DDS_IFACE=$(ip route get 192.168.123.11 | awk '{for(i=1;i<=NF;i++) if($i=="dev") print $(i+1)}')
sudo ./inspire_g1 --network=$PC2_DDS_IFACE

# PC2 终端 2：图像服务

source /home/unitree/miniconda3/etc/profile.d/conda.sh
conda activate teleimager_dual_clean

export PYTHONPATH=/home/unitree/miniconda3/envs/teleimager/lib/python3.10/site-packages:$PYTHONPATH
export PYTHONPATH=/home/unitree/librealsense/build/wrappers/python:$PYTHONPATH
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH

cd /home/unitree/g1_teleop_dual_clean/xr_teleoperate_dual_clean/teleop/teleimager

teleimager-server --rs


# Host 终端 1：双端口转发
sudo pkill -9 -f "socat TCP-LISTEN:60000" || true
sudo pkill -9 -f "socat TCP-LISTEN:60001" || true

sudo bash -c '
socat TCP-LISTEN:60000,bind=0.0.0.0,reuseaddr,fork TCP:192.168.123.164:60000 &
socat TCP-LISTEN:60001,bind=0.0.0.0,reuseaddr,fork TCP:192.168.123.164:60001 &
wait
'

# Host 终端 2：teleop
conda activate /mnt/nvme2/HJ/conda_envs/tv_dual_clean

sudo rm -f /tmp/cdds.LOG /tmp/cdds.xml
sudo chmod 1777 /tmp

export HOST_WIFI_IP=192.168.222.244
export DDS_IFACE=eth1

cd /mnt/nvme2/HJ/ws/xr_teleoperate_dual_clean/teleop

python teleop_hand_and_arm.py \
  --input-mode hand \
  --display-mode ego \
  --arm G1_29 \
  --ee inspire_dfx \
  --img-server-ip $HOST_WIFI_IP \
  --network-interface $DDS_IFACE \
  --record


# PICO 页面

http://192.168.222.244:60001

https://192.168.222.244:8012/?ws=wss://192.168.222.244:8012