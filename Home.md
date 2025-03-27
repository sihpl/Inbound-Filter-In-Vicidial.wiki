Welcome to the Inbound-Filter-In-Vicidial wiki!

## 🛠️ How to do it?

### ✏️ edit `/etc/asterisk/extensions.conf`

Change from:

```conf
[trunkinbound]
exten => _X.,1,AGI(agi-DID_route.agi)
exten => _X.,n,Hangup()


[trunkinbound]
exten => _X.,1,AGI(/usr/src/agi-scripts/whitelist.php,${CALLERID(num)})
exten => _X.,n,AGI(agi-DID_route.agi)
exten => _X.,n,Hangup()

