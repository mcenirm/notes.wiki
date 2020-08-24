## anyconnect libcsd.log and cscan.log

Location: `$env:LOCALAPPDATA\Cisco\Cisco HostScan\log`

libcsd.log regex for tab-separated results:
* Find: `^\[([^\]]+)\]\[([^\]]+)\]([^:]+): (\S+) Thread Id: (0x\S+) File: (.:\\.*) Line: (\d+) Level: (\S+) (.*)$`
* Replace with: `$1\t$2\t$3\t$4\t$5\t$6\t$7\t$8\t$9`
* Fields: Timestamp,Module,Context,Name,Thread,File,Line,Level,Message
