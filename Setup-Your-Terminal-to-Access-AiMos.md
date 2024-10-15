once you have your nlu password, you may follow these steps:

1. Go to your terminal and search .ssh/config
2. Edit with any sort of text editor, vim is conventional for terminal purposes. 
  i.e. `vim .ssh/config`
3. paste into your .ssh/config file:
* Edits to be made: replace NLUG(xxxx) [replace with cci account]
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
        ProxyCommand ssh -q -W %h:%p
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