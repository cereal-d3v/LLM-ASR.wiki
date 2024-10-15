## SSH Configuration Setup for NLU

Once you have your NLU password, follow these steps to configure your SSH access:

1. **Open your terminal** and locate the `.ssh/config` file. You can use the `find` command or navigate directly to the `.ssh` directory.

    ```bash
    cd ~/.ssh
    ```

2. **Edit the `.ssh/config` file** with any text editor. Using `vim` is conventional for terminal purposes. To open the file with `vim`, use the following command:

    ```bash
    vim .ssh/config
    ```

3. **Copy and paste** the following content into your `.ssh/config` file. Make sure to replace the `NLUGvlsz` with your actual CCI account username (replace "NLUG(xxxx)" with your CCI account).

    ```bash
    Host cci01
        HostName blp01.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPath ~/.ssh/control:%h:%p:%r
        ControlPersist yes

    Host cci02
        HostName blp02.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPath ~/.ssh/control:%h:%p:%r
        ControlPersist yes

    Host cci03
        HostName blp03.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPath ~/.ssh/control:%h:%p:%r
        ControlPersist yes

    Host cci04
        HostName blp04.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPath ~/.ssh/control:%h:%p:%r
        ControlPersist yes

    Host fen01
        HostName dcsfen01.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci01

    Host fen02
        HostName dcsfen02.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci02

    Host fen03
        HostName dcsfen03.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci03

    Host fen04
        HostName dcsfen04.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci04

    Host npl01
        HostName nplfen01.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci01

    Host drp01
        HostName drpfen01.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci01

    Host drp02
        HostName drpfen02.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci02

    Host erp01
        HostName erpfen01.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci01

    Host erp02
        HostName erpfen02.ccni.rpi.edu
        User NLUGvlsz
        ControlMaster auto
        ControlPersist yes
        ControlPath ~/.ssh/control:%h:%p:%r
        ProxyCommand ssh -q -W %h:%p cci02
    ```

4. **Save and exit** the editor. If using `vim`, type `:wq` and hit enter.

Once this is set up, you should be able to connect to the desired hosts using your CCI account credentials.
