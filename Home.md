STATUS UPDATE 2014-06-28
This project is not dead. Significant work has been done offline including getting the Realm.Editor back up and running. However, this project reached its google projects svn quota and despite multiple requests they have not yet increased it (or reset my svn repository). Until such time as they do (or I find an alternative, better, location to host the mud project) I will continue to work offline.

Introduction
RealmMUD is a Multi-user dungeon (a text-based roleplaying game that can be played by multiple users over telnet). It is an evolution of an idea started many years ago and originally began its life as a AD&D 2nd edition MUD written in C, but over the years has evolved and been rewritten to use C++, Lua, and now finally C#.

The goal of RealmMUD has always been to create a code-base that was similar, yet different from your traditional Diku, Smaug, Merc, etc MUDs and to reflect a little of my experiences with MMORPG development as well as development of MUSE/MUSH "soft" code years ago. It has also proven to be a test-bed for programming as well as game design ideas and concepts.

Some of the features of RealmMUD are:

Live and Static Game data housed using SQL Server 2012 and managed using the Entity Framework (version 5.0).
Heavily unit-tested. Over 80% code coverage on the Realm.Libraries and a growing percentage (over 10% now) on the main server segment.
Built-in MXP support.
Multi-threaded
Game system design has been influenced by D&D 4th edition, but is not based on it.
Database schema and scripts are managed using Sql Server Data Tools (SSDT)
C# project for a custom game data and property Editor
Early on development consisted of two people and some of the core concepts from that development remain, but for the last ten years it has been a "one-man-job" so to speak. Help and feedback are welcomed.

Project Development
Visual Studio 2012
ReSharper? 7.1.2
VikingErik?.LuaInterface? (1.0.4 for Lua 5.1 integration)
VSLua plugin
SQL Server 2012
Entity Framework 5.0
Moq (4.2.14 for unit testing)
Log4net (2.0.3 for logging)
NCalc (1.3.8 for expressions)
NUnit (2.6.3 for Unit Testing)
Projects
RealmMUD currently consists of three solution projects.

Realm - This is the server component that drives the actual game.
Realm.Editor - This is the content editor.
Realm.Build.Tool - A specialized tool that is run when the Realm server is compiled, it generates a Globals.cs file for both Server and Editor from database values.
Realm.Database - SSDT project for managing the database schema and deployment scripts.
Realm.Common - Contains all of the libraries used by the various solutions.
Realm.Web - ?