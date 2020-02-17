Development workflow
====================

For code review I suggest Google review board. Currently located at  https://fermicloud140.fnal.gov/reviews. Its advantage over GitHub review is that it is far more powerful. 

Go to this site and register. Accessible from Fermilab network only. So need VPN for off-site access. 

Install RBTools 

```
yum install RBTools
```

Edit `~/.reviweborc`

```
echo "REPOSITORY = \"git://github.com/HEPCloud/decisionengine.git\"" > ~/.reviewboardrc
```

Edit `~/.gitconfig` by adding:

```
[reviewboard]
        url = https://fermicloud140.fnal.gov/reviews
```

Suggested development cycle: 

```
 git clone https://github.com/HEPCloud/decisionengine
 git pull
 git checkout -b <my branch>
``` 

Work on you branch, periodically rebase from master 

```
 git rebase master 
```




 

  
