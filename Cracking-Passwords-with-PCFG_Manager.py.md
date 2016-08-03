## Requirements
- Python3
- The "chardet" python package. Use pip3 install chardet. This is used to detect encoding of your training password sets.

## Training a New Ruleset
First make sure the password dataset you are training on fulfills the following requirements:
- It contains duplicate passwords. If twenty users picked '123456' as their password then '123456' should show up in your training set 20 times. This is very important, otherwise the grammar won't realize that '123456' is a common password!
- The training dataset looks somewhat similar to the passwords you want to crack. If the training dataset only has lowercase passwords but you want to crack passwords with case mangling, you are going to run into problems
- There's at least 50k passwords in your training set. Any less then that and your grammar is going to be pretty sparse.
- The training passwords should be saved in a flat newline delimitated file. Do not include usernames or hashes. I know there's some code in there to process John the Ripper POT files. I don't recommend using that since if the hash is unsalted you will not get duplicate passwords included in your training

Now run the included pcfg_trainer.py
- python3 pcfg_trainer.py -t training_passwords.txt -o My_New_Rule

## Help Page for the PCFG Trainer
    python_pcfg_cracker laki$ python3 pcfg_trainer.py -h
    
                                          ____ 
                                        .-~. /_"-._ 
     -.                                / /_ "~o\  :Y 
      \                               / : \~x.  ` ')
       Y                             /  |  Y< ~-.__j
       !                       _.--~T : l  l<  /.-~
      /                ____.--~ .   ` l /~\ \<|Y   _____   _____ ______ _____ 
     /            .-~~"        /| .    ',-~\ \L|  |  __ \ / ____|  ____/ ____|
    /            /     .^   \ Y~Y \.^>/l_   "--'  | |__) | |    | |__ | |  __   
              .-"(  .  l__  j_j l_/ /~_.-~    .   |  ___/| |    |  __|| | |_ |
             /    \  )    ~~~." / `/"~ / \.__/l_  | |    | |____| |   | |__| | 
    \    _.-"      ~-{__     l  :  l._Z~-.___.--~ |_|_____\_____|_|    \_____| 
     ~--~           /   ~~"---\_  ' __[>          |__   __|      (_)            
                 _.^   ___     _>-y~                 | |_ __ __ _ _ _ __   ___ _ _
       .      .-~   .-~   ~>--"  /                   | | '__/ _` | | '_ \ / _ \ '__|
    \  ~-"         /     ./  _.-'                    | | | | (_| | | | | |  __/ | 
     "-.,__.,  _.-~\     _.-~                        |_|_|  \__,_|_|_| |_|\___|_| 
            ~~     (   _}       
                   `. ~(
                     )  \ 
                    /,`--'~\--'~\ 
    ASCII art credit to Row ~~~~~~~~~~~~~~~~~~~~~~~~Written by Matt Weir     
    
    
    usage: pcfg_trainer.py [-h] [--output RULESET_NAME] --training TRAINING_SET
                           [--encoding ENCODING] [--verbose]
    
    Generates PCFG Grammar From Password Training Set
    
    optional arguments:
      -h, --help            show this help message and exit
      --output RULESET_NAME, -o RULESET_NAME
                            Name of generated ruleset. Default is "Default"
      --training TRAINING_SET, -t TRAINING_SET
                            The training set of passwords to train from
      --encoding ENCODING, -e ENCODING
                            File encoding to read the input training set. If not
                            specified autodetect is used
      --verbose, -v         Turns on verbose output

## Cracking Passwords with John the Ripper
Note, use JtR just like you normally would. The only differences are that instead of an attack mode select "-stdin", and then pipe the output of pcfg_manager.py into it:

    python3 pcfg_manger -r Default | ./john -stdin -format=raw-md5 passwords.hsh

## Cracking Passwords with Hashcat
Note, it is highly recommended to use Hashcat 3.0 or newer.  Use hashcat as you normally would but don't specify an attack type and pipe the guesses from pcfg_manger.py into it. For the example below it is cracking raw MD5:

    python3 ./pcfg_manager.py -r Default | ../../../../hashcat/hashcat/hashcat -m 0 passwords.hsh