---
id: vm_compatibility_check
aliases: []
tags: []
---
# VM Compatibility Check

The following command can be used to perform a VM compatibility check

```bash
#!/bin/bash

echo "=== VM Compatibility Check ==="

echo -e "\n[CPU Information]"
lscpu | grep -E 'Architecture|Model name|Virtualization|Hypervisor'

echo -e "\n[Hardware Virtualisation]"
if grep -qw vmx /proc/cpuinfo; then
    echo "PASS: Intel VT-x supported"
elif grep -qw svm /proc/cpuinfo; then
    echo "PASS: AMD-V supported"
else
    echo "FAIL: Hardware virtualisation not detected"
fi

echo -e "\n[KVM Support]"
if [ -e /dev/kvm ]; then
    echo "PASS: /dev/kvm exists"
    ls -l /dev/kvm
else
    echo "FAIL: /dev/kvm not available"
fi

echo -e "\n[KVM Kernel Modules]"
lsmod | grep kvm

echo -e "\n[Memory]"
free -h

echo -e "\n[Disk Space]"
df -h /

echo -e "\n[Virtualisation Environment]"
systemd-detect-virt

echo -e "\n=== Check Complete ==="
```
