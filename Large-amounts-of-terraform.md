Dealing with piles of code or more and more infrastructure within code will result in slower plans being produced, possible api limits or throttling, timeouts etc... 

The best reccomendation is to berak down to smaller configuration files / folders or projects for example 1 folder for just vms, 1 for storage accounts so only one resource type needs executing think of this as layers of an onion. 

utilising commands such as `target=XYZ `and `refresh=false` when running terraform can help 