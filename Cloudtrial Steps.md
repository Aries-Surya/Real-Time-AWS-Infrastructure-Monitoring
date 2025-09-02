# How to Create an EC2 Instance and Set Up a CPU Utilization Alarm - Notes

---

## Step 1: Launch Your EC2 Instance

* Head over to the **EC2 Dashboard** in AWS.
* Click **Launch Instance**.
* Choose the **Amazon Linux 2** AMI.
* Pick the **t2.micro** instance type (this one’s free tier eligible).
* Make sure it’s set to use the **default VPC**.
* Don’t forget to **auto-assign a public IP** so you can connect.
* If you want, enable **detailed monitoring** for more frequent metrics.
* Launch it with your key pair.

---

## Step 2: Connect to Your Instance

Once it’s running:

* Use EC2 Instance Connect in your browser *or*
* SSH in with this command (replace with your IP and key):

```bash
ssh -i your-key.pem ec2-user@your-instance-public-ip
```

---

## Step 3: Install What You Need

On the instance, run:

```bash
sudo amazon-linux-extras install epel -y
sudo yum install stress -y
```

This installs the `stress` tool, which will let us create CPU load.

---

## Step 4: Set Up a CPU Utilization Alarm

* Open **CloudWatch** in AWS.
* Go to **Alarms > Create Alarm**.
* Find the CPU Utilization metric for your instance (`EC2 > Per-Instance Metrics > CPUUtilization`).
* Set it to alert you if CPU goes **above 15%**.
* Use a 1-minute period if you enabled detailed monitoring; otherwise, 5 minutes is fine.
* Give your alarm a name and save it.

---

## Step 5: Make Your CPU Work (Stress Test)

Back on your instance, run:

```bash
stress -c 2
```

This will load up two CPU cores. Watch your CloudWatch alarm — it should flip to **ALARM** once CPU usage crosses 15%.

---

## Step 6: Stop the Stress Test

Hit `Ctrl + C` to stop the load.

The alarm will eventually return to **OK** once CPU usage drops back down.

---

## Step 7: Clean Up

* Delete your CloudWatch alarm (in the CloudWatch console).
* Terminate your EC2 instance (in the EC2 dashboard).