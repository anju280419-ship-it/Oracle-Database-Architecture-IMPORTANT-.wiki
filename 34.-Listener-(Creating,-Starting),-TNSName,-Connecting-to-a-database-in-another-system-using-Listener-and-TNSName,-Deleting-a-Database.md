
# Listener:

## Listener is the link between an user and instance of the database. Like in an office one can only enter through th4 gate after the gatekeeper or security gaurds opens the gate for the visitor. In the same way an user can only connect with the instance of the database when the listener allows the user to connect.

<img width="738" height="595" alt="image" src="https://github.com/user-attachments/assets/24192784-d300-4140-a5d9-20064051cdbc" />

## This is where the listener should be in the Oracle Database Architecture Diagram.

<img width="1894" height="699" alt="image" src="https://github.com/user-attachments/assets/a4f12f49-9294-459d-8c1b-044ca4acff22" />

## Now a listener is there in our by default. We can see it by using this command in terminal in linux not inside dollar prompt of the database.

netmgr

<img width="1362" height="562" alt="image" src="https://github.com/user-attachments/assets/0d788789-0f1d-46d3-ac34-2400f79b3755" />

## Now we will not use the default created one. We will delete this and create our own.

# Create a Listener:
## Step 1: Do the network setting in the Linux virtual machine with the Ip address you are using.
## Step 2: Go to netmgr and click on the listener option and click on the + sign.
<img width="783" height="663" alt="image" src="https://github.com/user-attachments/assets/03bad8be-9730-4947-8a88-58c90353f618" />

<img width="785" height="665" alt="image" src="https://github.com/user-attachments/assets/2dc909c4-385b-4dc4-aed2-5ee9f5371f4c" />

<img width="784" height="660" alt="image" src="https://github.com/user-attachments/assets/fd7e6f73-5a37-4f05-b661-17d52175c07f" />

## Step 3: Give the Listener name, Ip address and the database it will serve.

<img width="782" height="656" alt="image" src="https://github.com/user-attachments/assets/a386096e-97bb-4933-bd00-7c6676f31743" />

<img width="793" height="659" alt="image" src="https://github.com/user-attachments/assets/8624c01f-6fb3-48aa-996a-a64eda4d9e87" />

## Give the Ip address of the bringed adapter here.

<img width="783" height="665" alt="image" src="https://github.com/user-attachments/assets/ea68aef2-ffeb-46a5-a543-2e033213303c" />

## Now in the port number it is given 1521. This port number is basically like a gateway for data packets. Like in a bank there are separate entrance for emplpyees, customers, vendors etc for security and other reasons. There are different port numbers in networking. 1521 is the port number for oracle data packets.

<img width="769" height="660" alt="image" src="https://github.com/user-attachments/assets/1626d2c5-2046-4138-9416-b9f46922694c" />

## Now give the database name which it would serve.

<img width="784" height="660" alt="image" src="https://github.com/user-attachments/assets/eeb76977-fbe5-4add-85ec-8c26cb40c58d" />

## Step 4: Save the configuration.

<img width="708" height="604" alt="image" src="https://github.com/user-attachments/assets/1b28acdb-569a-471e-8688-4933ff42ddc6" />

## Step 5: Check this location.

## ORACLE_HOME is a Linux variable and by $ORACLE_HOME we are going into the location by shortcut.

<img width="692" height="172" alt="image" src="https://github.com/user-attachments/assets/927e2fb1-ca6f-4a70-b06b-1b93d79078f8" />

## This listener.ora file got created when we created the listener.

<img width="1032" height="416" alt="image" src="https://github.com/user-attachments/assets/5a8f5116-c7b7-4a50-a4f2-f9e052678359" />

## Step 4: Start the listener.

## lsnrctl start listener_name

<img width="895" height="583" alt="image" src="https://github.com/user-attachments/assets/32fe37b7-1559-43ee-bf12-29617266c104" />

## With the help of listener other user can login to the database. See with listener we can login as root user but when we stop (??)

<img width="816" height="635" alt="image" src="https://github.com/user-attachments/assets/4caca112-2470-4057-a560-4389c08f3648" />

## Note: Another way to start the listener using another prompt (lsnrctl):

<img width="905" height="762" alt="image" src="https://github.com/user-attachments/assets/a6aa6234-6e4f-4867-af8b-76f97f8431b0" />

<img width="897" height="431" alt="image" src="https://github.com/user-attachments/assets/57b782ed-1353-496d-97be-010540fa64e4" />

## Anther way of creating a listener:

## See as I am currently using a Wifi as a network the Ip can change. If that happens the we would need to change the Ip manually in the listener. In the industry this is not a problem as they generally have a dedicated Ip to their server which doesn't change frequently. But its not in my case. So I can create the listener using hostname too.

<img width="357" height="69" alt="image" src="https://github.com/user-attachments/assets/ea4b4f85-95d7-492e-a545-7b5820dfbae8" />

## Put this hostname in the listener Ip address place.

<img width="774" height="660" alt="image" src="https://github.com/user-attachments/assets/0ceb4c23-21e4-4787-b0c8-c1affdd20ba1" />

## This is normally a bad idea for a dedicated Ip address associated with a server because there can be multiple same hostname under the same industry associated with the server. But for me this works because I don't have a dedicated Ip address.

# TNSName:

## To understand TNSNames lets understand this scenario. To enter an office someone needs to show an Id card to the security gaurd to verify their indentity. TNSNames is this Id card which an user needs to show to the security gaurd (Listener) of the database to login to the database.

# Create a TNSName:

## The steps are much simillar to creating a Listener.

## Step 1: Start the netmgr and go to service naming.

<img width="787" height="662" alt="image" src="https://github.com/user-attachments/assets/f93b43f5-a7cb-4aac-82e5-8e26555b1cfc" />

## Step 2: Click on + and give name to the TNSName and click on next.

<img width="779" height="649" alt="image" src="https://github.com/user-attachments/assets/5d646149-58d5-408b-9bd7-ee8c8fb1adac" />

## Step 3: Click on TCP/IP (Internet Protocol), give the IP adreess, port number and the database it will serve.

<img width="782" height="659" alt="image" src="https://github.com/user-attachments/assets/cdfa68a4-2723-4b42-926f-5c0313bb461b" />

## Give the Ip address (if you have a dedicated Server Ip address) or the hostname (if you use a portable network like Wi-fi) like we used in case of Listener and the port number and then click on next.

<img width="774" height="662" alt="image" src="https://github.com/user-attachments/assets/d15324d5-f916-44ff-a55c-d1073af2ad91" />

<img width="781" height="657" alt="image" src="https://github.com/user-attachments/assets/a9aa9e8c-0a9d-44bf-b7f4-738470ee504f" />

## Give the database name in place of the service name. Now

<img width="777" height="662" alt="image" src="https://github.com/user-attachments/assets/44faec15-679d-4529-818e-4cc3513ff43f" />

## Now you can specify the type of server you have in connection type. In my case I give dedicated server and click on next.

<img width="788" height="664" alt="image" src="https://github.com/user-attachments/assets/9d35ec80-2a64-48c6-9dad-b5a84f1324f6" />

## Step 4: Click on finish and save the configuration.

## Step 5: Again check on the same location of the listener file.

<img width="560" height="132" alt="image" src="https://github.com/user-attachments/assets/da70d32c-60c8-4dc2-a482-d364f62cd767" />

<img width="1035" height="300" alt="image" src="https://github.com/user-attachments/assets/f0591299-a44c-45ab-8223-bf04658d1f0e" />

## Starting the tnsnames: Use the command tnsping tnsname name

<img width="1682" height="239" alt="image" src="https://github.com/user-attachments/assets/f911b40d-3d47-4f2d-beb3-f0fe06b38120" />

## Connecting to a database of different system using both Listener and TNSName:

## Here using hostname in listener can create problems in connecting as both our machines has same host name. So lets change the listener and tnsnames to have Ip address instead of hostname.

<img width="1054" height="502" alt="image" src="https://github.com/user-attachments/assets/dff2b128-d282-4ca2-a63c-54df2b24e4f3" />

<img width="1003" height="287" alt="image" src="https://github.com/user-attachments/assets/69008e99-327f-4ece-9c41-af2cacbbc7cb" />

## Step 1: Start both the machines.

## Step 2: Bring the tnsname.ora file from server to the client machine.

<img width="1869" height="188" alt="image" src="https://github.com/user-attachments/assets/32fef502-f831-49b3-8b0a-0e319a82a7ad" />

## Step 3: Make sure the listener and the database is started in the server.

## Only the sysdba of the server can connect to the database without the listener.

<img width="653" height="349" alt="image" src="https://github.com/user-attachments/assets/c6e7fe0e-8825-4d4f-8840-7372e03e543a" />

<img width="895" height="604" alt="image" src="https://github.com/user-attachments/assets/a7638864-c032-45ca-b151-de55b0a07a66" />

## Step 4: Sometimes the connectivity can show problems. So run this.

## systemctl stop firewalld

## To stop the firewall. In industry the firewall is already configured to allow connection on port 1521 done by network team. So this is not necessary in industry.

<img width="482" height="89" alt="image" src="https://github.com/user-attachments/assets/4fba8211-384b-4b9d-818b-f326864cc760" />

## Step 5: Run this command sqlplus sys/oracle@(tnsname name) as sysdba on the client

## sys is the user, oracle is the sys user pssword of the shop database.

<img width="716" height="348" alt="image" src="https://github.com/user-attachments/assets/6e633e94-9e58-4077-9be6-749ef8d1113e" />

## In client there is no shop database.

<img width="699" height="523" alt="image" src="https://github.com/user-attachments/assets/6bcbae04-5ba7-4286-bfec-b78f9495091b" />

## So we have connected to a database in server from a separate client machine.

# Delete a Database:

## Step 1: Open the dbca.

<img width="653" height="329" alt="image" src="https://github.com/user-attachments/assets/5ccc0212-9f4e-4ce2-992b-f52a073c4bcd" />

<img width="815" height="624" alt="image" src="https://github.com/user-attachments/assets/7bd001e1-92e9-44a1-985d-dbb7cb8cc876" />

## Step 2: Select the database you want to delete.

<img width="818" height="619" alt="image" src="https://github.com/user-attachments/assets/4b7cc5d5-5412-4b46-b8b0-4ebb9cd84510" />

## Step 3: Give the password of the sys user.

<img width="815" height="614" alt="image" src="https://github.com/user-attachments/assets/28f833a2-625d-4f25-9e8c-dffa996ff6c0" />

## Step 4: Follow the steps.

<img width="814" height="615" alt="image" src="https://github.com/user-attachments/assets/be4da0e7-6711-4fc9-a072-bafe04981b82" />

<img width="814" height="618" alt="image" src="https://github.com/user-attachments/assets/8802990d-391d-42c8-88c2-730b22f459a7" />

## Step 5: This following physical files will be deleted with the database deletion. Click on finish.

<img width="821" height="622" alt="image" src="https://github.com/user-attachments/assets/65ae51bb-d876-4059-9e60-f033c4c696c4" />

<img width="824" height="619" alt="image" src="https://github.com/user-attachments/assets/416fa003-ac3c-45d1-ae72-f5e9837f1bca" />

There its completed. The database has been deleted.## 

<img width="817" height="627" alt="image" src="https://github.com/user-attachments/assets/47fa976d-0cee-4f9a-9c15-5fd549df4b72" />
