# Current state

![image](https://github.com/user-attachments/assets/c68ab68b-b134-4ef9-9ea4-8d36762801f5)


Expressroute doesnot have spoke Vnet(172.2.x,x)

![image](https://github.com/user-attachments/assets/0adbe8e7-5b55-4536-bb38-7343222da5b9)

# Resolution Step 1{Hub vcn}
To resolve this error, you need to ensure that the AllowGatewayTransit flag is set to true on the remote peering in the MainHub_VNet. This will allow the UseRemoteGateways flag to be set to true on the peering in the MainSpoke_VNet.

Here's what you can do:

Navigate to the MainHub_VNet in the Azure Portal.
Locate the peering configuration for Mainhub_to_Mainspoke_Peering.
Set the AllowGatewayTransit flag to true.
Save the changes and try to save the virtual network peering again.

![image](https://github.com/user-attachments/assets/af06f2a2-f8b8-4181-9462-2429e0ce747e)

enable yellow button
![image](https://github.com/user-attachments/assets/cf0ad505-8c28-4c47-9837-91ce4676bf8c)


After enabling

![image](https://github.com/user-attachments/assets/2e2b92c9-35b2-431a-9e31-cfa3a4234c9c)

# At spoke side

Enable below two option

![image](https://github.com/user-attachments/assets/891d69f4-76fd-477e-888a-4c2df9d57195)


# Its now reflecting in express route

![image](https://github.com/user-attachments/assets/2120d0f5-dcd3-4763-a1b2-ec58bb1ab052)

# Now spoke to spoke traffic is enabled

At OCI end

![image](https://github.com/user-attachments/assets/4445a28c-58be-4a87-a62f-e4da01005a01)


At Azure end{Spoke Vnet}
![image](https://github.com/user-attachments/assets/f11b657e-66c1-4768-a0bb-7079c112962a)


At OCI End

Add route for spoke subnet
![image](https://github.com/user-attachments/assets/8a4c8bc4-4176-4e1f-a29a-8abac9e5223e)


![image](https://github.com/user-attachments/assets/4d36358e-39b5-46d4-a824-d4f487d139cc)
