gh cs ssh -- -XY



Use x11 forwarding.

+On the codespaces, ssh X11 forwarding is enabled by default. 

+Just make sure to install xauth package, 
```
sudo apt-get update

sudo apt-get install xauth
```

+then connect to codespaces use gh cs ssh -- -X.




https://x410.dev/cookbook/enabling-ssh-x11-forwarding-in-visual-studio-code-for-remote-development/



Reference:

https://stackoverflow.com/questions/72676914/how-to-enable-gui-app-in-github-codespaces