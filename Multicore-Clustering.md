These instructions were validated using a fresh install of Debian 12, running OSSS as root.

# Install Dependencies & OS Configuration

1. Install Debian 12
2. Execute `apt-get install make g++ libssl-dev libz-dev git`
3. Run `ssh-keygen` (use defaults)
4. edit /etc/ssh/sshd_config - uncomment PermitRootLogin prohibit-password, PubkeyAuthentication yes
5. `cat ~/.ssh/id_rsa.pub > ~/.ssh/authorized_keys`
6. `chmod 600 ~/.ssh/authorized_keys`
7. `systemctl restart sshd`
8. test by running `ssh localhost` and ensure you get logged in without needing to type a password

# Compile  & Install OSSS
```
git clone https://github.com/twistdroach/open-source-search-engine.git
cd open-source-search-engine
make -j$(nproc)
make install
cp /root/open-source-search-engine/hosts.conf /var/gigablast/data0/
```

# Optional: Run as non-root user
1. Create a new user
2. `chown -R <user> /var/gigablast`
3. Complete the rest of these steps as that user

# Configure cluster

Run `vi /var/gigablast/data0/hosts.conf` to edit the cluster configuration.  It should like:
```
0 5998 7000 8000 9000 127.0.0.1 127.0.0.1 /var/gigablast/data0
1 5997 7001 8001 9001 127.0.0.1 127.0.0.1 /var/gigablast/data1
2 5996 7002 8002 9002 127.0.0.1 127.0.0.1 /var/gigablast/data2
3 5995 7003 8003 9003 127.0.0.1 127.0.0.1 /var/gigablast/data3
4 5994 7004 8004 9004 127.0.0.1 127.0.0.1 /var/gigablast/data4
5 5993 7005 8005 9005 127.0.0.1 127.0.0.1 /var/gigablast/data5
6 5992 7006 8006 9006 127.0.0.1 127.0.0.1 /var/gigablast/data6
7 5991 7007 8007 9007 127.0.0.1 127.0.0.1 /var/gigablast/data7

num-mirrors: 0
```

# Install the cluster
```
cd /var/gigablast/data0
./gb install
```

# Start the cluster
`cd /var/gigablast/data0 && ./gb start`

# Check status of the cluster
Navigate to `http://<ip address>:8000` to view the application.

To see the status of the cluster as a whole, navigate to `http://<ip address>:8000/admin/hosts`
