# Welcome to the ITMORemindBot wiki!

## First words
Here is the Telegram bot that can remind about tasks to ITMO students.
The idea of this bot came to my head when I'd got a lot of studying debts. I did not know how to resolve the problem when I forget about the tasks. The notes do not help with it, because when adding new ones the old ones go to the end of the list and can be easily be forgotten. In ITMO, there are many students that constantly face the same problem. So creating such project is necessary to help myself and another students to resolve this.

## Functionality
This bot offers 3 general minimal functions:
- adding tasks
- deleting tasks
- marking them as done or undone
- reminding about them every 6 hours
I think the last function is the killer-feature, as developers love to say. I have seen no bots with this function that would be specially for students, so this bot is unique for this.

## Used technologies
There are not so many technologies used for creating this project, because it is very simple. The bot is written in `Python 3.12`. The library for creating bots is `python-telegram-bot`. It is asynchronous so the bot theoretically can stand large loads and high amount of users. It uses `sqlite3` database for storing the data about the task a user has to have been done by the deadline. This database is fast enough for this goals. For documenting, `doxygen` was used.

Some another features:
- All the actions are done through [Telegram commands](https://github.com/avkuronen/ITMORemindBot/blob/main/main.py?#L135-L209)
- The code is written in the [object-oriented style](https://github.com/avkuronen/ITMORemindBot/blob/main/main.py?#L19-L128)
- [Coroutines](https://github.com/avkuronen/ITMORemindBot/blob/main/main.py?#L213) are used
- The DRY principle is followed, the repeating actions are written as functions
- Also KISS principle is followed, the code is minimalistic and stored in one file only

Installation and usage are described in [README.md](https://github.com/avkuronen/ITMORemindBot/blob/main/README.md)

## Last words
In the addition to reminding about the tasks, that is obviously useful, creating such bots can help to learn how to work with APIs, organize databases, work with classes in Python and another programming languages.