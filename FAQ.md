### I need to restart/reboot my server/VPS what should I do?

> Before the reboot, just stop MN with "billiecoin-cli stop" wait 10 seconds then reboot VPS. Next just start MN with "billiecoind -daemon" and your done. The sentinel cron job will resume. If the process is under 2 minutes your MN should remain Enabled, but just check in your wallet in case the MN needs to be restarted.

### How many masternodes can I setup on the same Server with same IP address?

> Having multiple masternodes on same IP/server is not recommended, not supported and absolutely not encouraged. since the goal here is to have a strong network spread around the world. multiple masternodes on one IP is more damaging for the network and not fare to the community.