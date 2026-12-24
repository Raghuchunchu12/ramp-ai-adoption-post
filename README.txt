openssl cms -decrypt -inform DER -inkey <private key> -in HTZ-T11917-pr3-20261120-201127.tgz.p7m | tar xz

C:\Program Files\nodejs\node.exe

# Add to current PowerShell session (example if found in C:\Program Files\nodejs)
$env:Path = "C:\Program Files\nodejs\node.exe"
node -v
npm -v