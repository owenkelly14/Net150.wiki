TASK 1:
![{50C7D41F-F026-4AD6-A289-3148BCA39EEA}](https://github.com/user-attachments/assets/2bde9890-f750-4b51-a675-a677545f4e02)
The laptop on the 1.1 network had no default gateway

I took no specific approach for this task I just opened the config of the laptop and saw it missing


TASK 2:
![{985D41BA-99FA-4FB4-B541-41102023E525}](https://github.com/user-attachments/assets/e57ac98d-bfeb-4f79-8caa-8eecdfabb5a4)
The port status for the 1.1 network was set to off and there was no IP address assigned to it.

I figured this out because packet tracer showed red triangles on the connection indicating it wasn't on


TASK 3:
![{87804BE1-79AA-4046-A60D-7945A018D5CD}](https://github.com/user-attachments/assets/790a07e1-12c8-4474-b923-fd2517bcc72e)
The cabling was all messed up. cables were in the wrong ports and after rewiring the whole network all pings went through

Using the top down method, I checked everything ending with the cabling which ended up being the problem

TASK 4:
![{85C1077C-EAF0-47A9-8823-AE36D5E431A7}](https://github.com/user-attachments/assets/6fe0e9e8-769d-4e6e-aee7-a193681d5bff)
It was missing a static route on router 3. I spent a lot of time trying to route it to the default gateway instead of the Net address.

I used the Follow the path method. Using the PDU ping I found which router didn't have all the required static routes

TASK 5:
![{B91409DE-4C16-4FC9-98E0-57E997D520C7}](https://github.com/user-attachments/assets/9aa95906-e82b-47e5-bb1f-d17e77e3e664)
I made sure each device was connected to the correct VLAN and rewired the laptops to be on Fa/1 

After seeing two categories of devices, I assumed it was going to be an issue with the VLANS.  
