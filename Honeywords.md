# Honeywords

## Generating Honeywords Example
The following command will generate 100 honeywords from a saved grammar

    python3 honeyword_gen.py -r Default -n 100

## Common Honeyword Issues
+ You need a saved grammar to generate honeywords from. Currently I haven't created one for this git repo so you will first have to use the pcfg_trainer.py program to create one from an existing password list

+ Make sure your grammar is generated from a password list that contains duplicates. For example if '123456' doesn't show up often in the training set then it won't look like a common password to the honeyword generator

+ There still are serious gaps in the grammar the honeyword generator uses. For example, people often use usernames or e-mail addresses in their passwords but there is currently no way to incorporate that into the generator. Also common corporate password habits, (such as putting "spring16" at the end of a password to deal with password change polices), haven't been implemented yet. 

+ The passwords on average appear somewhat more complicated/stronger than what appears in the training set. This is due to weaknesses in the training program/grammar. As those get better the honeyword generation will also improve

+ The honeywords \***will**\* leak information about the training set. Please keep that in mind

+ If you want the honeywords to conform to a password creation policy I would recommend training the grammar on passwords that meet that policy. With the current way the included training program works, you will also need to do some post-creation validity checks using a different program, (like grep), to filter out honeywords that don't meet the password creation policy.

## Example Honeywords Generated With This Tool
**My apologies for the non-work appropriate words but that's how people create passwords**

    >python3 honeyword_gen.py -r Test -n 100

    Honeyword Generator version 3.1
    Written by Matt Weir
    Sourcecode available at https://github.com/lakiw/pcfg_cracker
    
    Loading the rules file
    Rules loaded
    
    Generating Honeywords
    --------------------------------
    671149941
    mariposa
    24680076manguera
    m1a06
    abbieh
     birthday
    ruben1
    camille
    heather
    eduardo30
    rhadzar123456
    BABY27
    1012424
    ashtynn
    755555
    calzon16
    fkggcewi
    2681996
    tiger
    britney
    2104lisbeth
    jenicitalindalas
    arnold18
    04882120701
    0847438080
    parts28
    puypuy
    m091989
    777death
    ladida
    lokita36
    password
    lol123
    RAFAEL
    123456789
    143733
    borris85
    free15
    latinthugz
    rockme
    carito
    weaver95
    072590
    Bubsie
    junahbell91
    waylie91
    117198
    wellington
    123456
    shomocka2
    chester01
    sodoff2008
    Crystal
    sexydillon
    1234567890
    hepertyor
    smineo
    arli1994
    9726369292
    faggioni
    jan7784hf
    berrios66
    dughug
    malachi
    fuckyou1
    romania777
    katvin
    tlichoplayer
    suksan
    7catset
    raynak23
    trebmal
    biteme
    pelota
    thailand
    davejelek
    rufus.honda
    123456
    bubblegum
    photos
    bunnymuu
    1edwardluvranpha
    123456
    Jamaal
    4737613
    gita11
    k9788201
    171006
    carters
    annie4114
    chocolate
    d1life
    LOVEHINA76
    cornell2
    eliane8
    tigers11
    211204
    amotebebe
    angelito
    yahomail
