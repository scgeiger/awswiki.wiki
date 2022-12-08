Security groups decide where you can enter your remote resources. Pick only IP addresses that you access frequently- do not use default options by AWS.

To set up your security group, navigate to 

AWS EC2 Console > Launch Instance 

and scroll down to "Network Settings". Click the button in the right hand corner of this box. 
  
![awswiki-secgroup-1](https://user-images.githubusercontent.com/45379939/206327148-f833a6a4-6e84-4390-8d26-48496d2adbf2.png)  


Select "Create security group" and give your group a meaningful name (eg. scgeiger-GIS-home). This can't be changed after the fact.

Review the description and edit as you see fit.


Now to regulate your inbound traffic. Port 22 is the default SSH port- we'll keep that. Under source type, select "Custom" and under Source, add all IP addresses you would like to use in reference to this machine. Give your IP addresses a meaningful description.
  
![awswiki-secgroup-2](https://user-images.githubusercontent.com/45379939/206327206-39c36aab-118b-4bec-9e23-77aedc981bd3.png)  
   
And voila. If you need to add more more roles, you can do so with the button below. 



