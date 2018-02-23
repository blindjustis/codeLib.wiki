# npm

npm is the node package manager.

Commands:
npm install <<package>>        install most recent version of <<package>> in project packages directory
npm install -g  <<package>>    install most recent version of <<package>> in global packages directory
npm install --save <<package>> install most recent version of <<package>> in project packages directory
and update packages.json 

npm install --save-dev <<package>> installs the most recent version of a tool <<package>> in project packages directory
                                    and update packages.json with the tool (not a reference package by the app)

npm install                     install the packages listed in the packages.json file

npm ls                          list installed packages

npm start                       run the app in the current directory - run start in packages file.


WATCH - some errors can be sown to a dodgey release version of npm. Soln is to install a previous version

npm list -g --depth=0       list the top level installed packages

