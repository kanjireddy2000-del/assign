# Screenshots pack — CMP-L035-0 Portfolio

Drop these into your repo preserving the folder structure below.

## Folder structure

```
screenshots/
├── fingerprint.png              (Environment Fingerprint — referenced in report)
├── fingerprint-vm-console.png   (UTM boot and ip -br a)
└── fingerprint-mac-nic.png      (Hostname + MAC/NIC + sudo prompt)

weeks/
├── week-01/w1-lynis-baseline-index-77.png
├── week-02/w2-credential-policy-verify.png
├── week-03/w3-ssh-ed25519-keygen.png
├── week-03/w3-ssh-login-success.png
├── week-04/w4-telnet-capture-and-purge.png
├── week-05/w5-apache-tls-ciphers.png
├── week-05/w5-apache-headers-hsts.png
├── week-07/w7-nmap-wireshark-decode.png
├── week-08/w8-hydra-blocked-w9-lynis-76.png
└── week-09/w9-final-lynis-comparison.png
```

## How to use

**Option A — SCP straight to the VM, then git commit:**
```
scp -i ~/.ssh/ops01_newadmin -r screenshots/* newadmin@192.168.0.22:~/cmp-l035-portfolio/screenshots/
scp -i ~/.ssh/ops01_newadmin -r weeks/* newadmin@192.168.0.22:~/cmp-l035-portfolio/weeks/
# Then in SSH session:
cd ~/cmp-l035-portfolio
git add screenshots/ weeks/
git commit -m "W0+: add terminal screenshots for Environment Fingerprint and Weeks 1-9"
git push
```

**Option B — Upload via GitHub web:**
Go to https://github.com/kanjireddy2000-del/assign → "Add file" → "Upload files" →
drag the folders in → commit.
