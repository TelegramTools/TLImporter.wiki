# What you will need

* VS 2017 Community with .NET Framework 4.5 installed

# Dependencies

Just open the project in VS and it will download all the NuGet packages for it, automatically.

This project uses TLSharp (thanks!) as a wrapper to connect to Telegram. I already included working sources in the TLImporter's source code, so you don't need to download anything else. Just open, and build

# Setting up

Open ``Program.cs`` file and edit the following lines:

``internal const int apiId = XXXXX; //Insert your apiID here``

``internal const string apiHash = "XXXXXXXXXXXXXXXXXXX"; //Insert your apiHash here``

Now, you are ready to build the app yourself.