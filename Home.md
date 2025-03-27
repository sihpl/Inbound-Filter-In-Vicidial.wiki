Welcome to the Inbound-Filter-In-Vicidial wiki!

## 🛠️ How to do it?

### ✏️ edit `/etc/asterisk/extensions.conf`

Change from:

```conf
[trunkinbound]
exten => _X.,1,AGI(agi-DID_route.agi)
exten => _X.,n,Hangup()



cd /usr/src/
mkdir agi-scripts
