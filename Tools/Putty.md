# Putty

##putty and a remote NPM

Using npm in Linux via PuTTY
If you’re working with Node/npm in Linux using the PuTTY application
in Windows, you might notice that you don’t get a clean
printout when using the npm commands. Instead of nicely defined
lines showing dependencies, you get strange characters.
To fix this problem, you need to instruct PuTTY to translate characters
using UTF-8 encoding. In PuTTY, click the Window-Translation option, and select UTF-8 from the drop-down
window.