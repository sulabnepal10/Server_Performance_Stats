#  Server Performance Monitoring Script

A Bash script to analyze key Linux server metrics including CPU, memory, disk usage, and process statistics.


##  Features
- **CPU Usage**: Total utilization percentage
- **Memory Analysis**: Used/Free with percentages
- **Disk Monitoring**: Filesystem usage stats
- **Process Tracking**: Top 5 CPU/Memory consumers
- **System Info**: OS, uptime, load average (stretch goals)

##  Quick Start
```bash
# 1. Download the script
wget https://raw.githubusercontent.com/sulabnepal10/server-performance-stats/main/server-stats.sh

# 2. Make executable
chmod +x server-stats.sh

# 3. Run it
./server-stats.sh
