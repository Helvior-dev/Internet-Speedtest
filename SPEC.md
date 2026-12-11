# Internet Speedtest specification

| Implemented behavior | Acceptance |
|---|---|
| Choose a Speedtest.net server and measure download, upload and latency. | An offline mock verifies server selection and conversion to Mbps/ms; a live run prints all three values. |
| Show progress during measurements. | The spinner stays active during work and stops when work ends. |

Measurements require internet access, transfer data, and depend on the selected server and network conditions.
