# Concept

Binding a Core set to the Thread pool scheduler

## implementation

### Linux
1. update config /etc/default/grub, e.g/ leave cores 0-4 non isolated and isolate 5-8

GRUB_COMDLINE_LINUX_DEFAULT="quiet splash isolcpus=5,6,7,8"

sudo grub2mkconfig -o /boot/grub2/grub.cfg

reboot

2. Java implementation that use JNI to bind the core set aligns with the isolation. i.e. a thread goes to a core
TBD

### Test

1. install perf, yum -y install perf
2. run perf for a thead, perf stat -u <tid>
3. if allowed, let those non isolated cores be busy and check even the thread on an isolated core is slept, such core is still being no busy which indicates no context switches or cpu migrations
