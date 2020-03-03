# Welcome to the SecureSignedMailService wiki!

The objective of this project is to show how we go about developing a secure system which protects its data and users.

We shall use C++, CMake, GTest and openssl to do this.

## Interfaces
1. User.h
    static bool createUser(std::string& name, std::string &password); // Create a user with the specified name
    bool deleteUser();
    static bool login(std::string &name, std::string &password);
    bool logout();
    
2. Cli.h // provides a user interface using commandline with following commands
   a. help- shows how to use this application
   b. signup
   c. login
   d. logout
   e. delete-account
   f. show-users - list all users of app
   g. send-msg - send a secure message to specified user
   h. read-inbox - read all incoming messages.


   