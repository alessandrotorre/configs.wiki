Download and put the ARM.BeagleBone-mouse config ( source: [ARM.BeagleBone-mouse](https://github.com/alessandrotorre/configs)) in this pattern /home/machinekit/linuxcnc/configs/.
If you don't have this pattern create it:

    ~ mkdir -p /home/machinekit/linuxcnc/configs/

    ~ cd /home/machinekit/linuxcnc/configs/

    ~ git clone https://github.com/alessandrotorre/configs.git

    ~ chmod sudo +x run.py

if you want to add the "user alert email" in the e_check component, you have to add the packege relative to the email smtp:

    ~ sudo apt-get install mailutils

Install and configure sstmp

    ~ sudo apt-get install ssmtp
    ~ sudo nano /etc/ssmtp/ssmtp.conf

Cancel everything and paste and copy the following text in the page writing your email and password and hostname :

    # Config file for sSMTP sendmail
    #
    # The person who gets all mail for userids < 1000

    # Make this empty to disable rewriting.
    root=user@gmail.com
    # The place where the mail goes. The actual machine name is required no
    # MX records are consulted. Commonly mailhosts are named mail.domain.com
    mailhub=smtp.gmail.com:587
    AuthUser=user@gmail.com
    AuthPass=yourpassword
    # UseTLS=YES
    UseSTARTTLS=YES

    # Where will the mail seem to come from?
    #rewriteDomain=

    # The full hostname
    hostname=beaglebone.localdomain
    # Are users allowed to set their own From: address?
    # YES - Allow the user to specify their own From: address
    # NO - Use the system generated From: address
    FromLineOverride=YES

In e_alert component change the following lines with your preferred email

    ~71	              fromaddr = "WRITE YOUR EMAIL"
    ~72                  toaddr = "WRITE YOUR EMAIL"

    ~96                  server.login(fromaddr, "WRITE YOUR PASSWORD")

Give the right permission of your mouse, and so you have to find its event number

    ~ cat /proc/bus/input/devices


I: Bus=0000 Vendor=0000 Product=0000 Version=0000
N: Name="tps65217_pwr_but"
P: Phys=
S: Sysfs=/devices/ocp.3/44e0b000.i2c/i2c-0/0-0024/input/input0
U: Uniq=
H: Handlers=kbd event0
B: PROP=0
B: EV=3
B: KEY=100000 0 0 0


And give the read and write permission to yours mouse event.
"N" is the number of yours mouse event:

    ~ sudo chmod go+rw /dev/input/eventN            

Install the developer package about machinekit

    ~ sudo apt-get install machinekit-dev

from the pattern /home/machinekit/linuxcnc/configs/ARM.BeagleBone-mouse/
Open the e_check.comp and enter your email in line 163:

system("cat pause.txt | mail -s \" Pause for filament\" user@email.com");

Compile and install the component
    ~ sudo comp --compile e_check.comp
    ~ sudo comp --install e_check.comp

Now you can try this wizard config with the e_check component

If you want a graph about your hal config, you can create a ".dot" file from the hal file typing:

    ~ ./net2dot2.py CRAMPS-mouse.hal >CRAMPS-mouse.dot

and a flow chart png, typing:

    ~ ./net2dot2.py CRAMPS-mouse.hal | dot -Tpng > CRAMPS-mouse.png

Remains to design a mouse_wheel case adapter to put the filament in contact with the mouse wheel and set the encoder scale, the maximum following error ERR_MAX and the sinchronization distance in the ini file.


If you want to test the single component you can type:

    ~ machinekit@beaglebone:/$ halrun
    ~ msgd:0 stopped
    ~ rtapi:0 stopped
    ~ halcmd: loadusr /home/machinekit/linuxcnc/configs/ARM.BeagleBone.CRAMPS-mouse/e_alert
    ~ halcmd: show pin
    ~ Component Pins:
    ~   Comp   Inst Type  Dir         Value  Name                             Epsilon         Flags
    ~     74        float IN              0  e_alert.cmd_a                    0.000010        0
    ~     74        float IN              0  e_alert.cmd_x                    0.000010        0
    ~     74        float IN              0  e_alert.cmd_y                    0.000010        0
    ~     74        float IN              0  e_alert.cmd_z                    0.000010        0
    ~     74        s32   IN              0  e_alert.program_line                             0
    ~     74        float IN              0  e_alert.steps_failed             0.000010        0
    ~     74        bit   I/O         FALSE  e_alert.write_send                               0
    ~ halcmd: setp e_alert.write_send 1
    ~ halcmd: Pause by e_check in x=  0.0  y=  0.0  z=  0.0  a=  0.0  program.line =  0  steps.failed =  0.0


