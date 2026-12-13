# MICo_Guide

![](https://github.com/user-attachments/assets/4e9cdfd5-7d4c-4ccb-81f3-8d9f03f199b8)

Repository with information related to the **MICo engine**, used in [Valkyria](https://vndb.org/p765) visual novels. Everything is stored inside the [wiki](https://github.com/TheVNConnoisseur/MICo_Guide/wiki) of this repository, and any file generated from the investigation done, will be included inside the main repository instead.

## Things done
### Version 1

- [X] Audio files
- [X] Container files
- [X] Debug mode
- [X] Image files
- [X] Initialization files

### Version 2

- [X] Audio files
- [ ] Container files
  - [X] Non-encrypted
  - [ ] Encrypted
    - [X] Version 1
    - [ ] Version 2
- [X] Debug mode
- [ ] Image files
  - [ ] AM2
  - [ ] MAL
  - [ ] MG2
    - [ ] Non-encrypted
    - [ ] Encrypted
      - [ ] Version 1
      - [ ] Version 2
      - [ ] Version 3
      - [ ] Version 4
      - [ ] Version 5
- [X] Initialization files
- [ ] Script files

## Files included

- Audio files
  - Source code for Ayame version 6.0.0
  - Source code for Selene (not used in any game but included for preservation purposes)

- [Bitch Switch ☆ Revolution -Houkago Gyaru Bitch Sakusei Playlist-](https://vndb.org/v59025)
  - IDA decompilation of the game's executable

- [Netoraren'ai -Ai Suru Kanojo ga Musunda Midara na Keiyaku-](https://vndb.org/v19908)
  - IDA decompilation of the game's executable

- [Nihiki no Marionette -Kouki Naru Shimai no Songen Houkai-](https://vndb.org/v55358)
  - 010 Editor .csv file of bookmarks
    - system.dat
    - seen0002.sdt (indicates the beginning of all opcodes)
  - IDA decompilation of the game's executable
  - `MICo_Debug.ini` sample file

## Extra notes

If for some reason some functions from IDA's decompilation don't seem to make too much sense in C, take a good look at this article of theirs: [https://hex-rays.com/blog/igors-tip-of-the-week-67-decompiler-helpers](https://hex-rays.com/blog/igors-tip-of-the-week-67-decompiler-helpers)

For making the decompilation possible, due to some variables being reused, this guide was followed: [https://hex-rays.com/blog/igors-tip-of-the-week-79-handling-variable-reuse](https://hex-rays.com/blog/igors-tip-of-the-week-79-handling-variable-reuse)
