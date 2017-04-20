# Project Journal

**April 20th, 2017:** (Bradley Evans) So I discovered a pull request in the original iCTF repository hosted by UCSB SecLab ( https://github.com/ucsb-seclab/ictf-framework/pull/17 ). Seems that someone wrote up a way to generate VMs locally, so I'm testing it. Problem now is that I do not have a "base VM" image as was originally used in the competition (the links are old and broken). 

So what to do now? From context (the README.md in the pull request's vmcreator/ directory) it seems that the "base VM" is simply some sort of basic Ubuntu install. Since the originals are not available, I should be able to roll a basic Ubuntu .vbox and test it in the configuration. My next question is how the VM is provisioned. I'm sure I'll find clues in the python code.

---
**April 14th, 2017** (Bradley Evans) Late post, but reposting from a Slack discussion
So. I'm in bevan006 (our testing server) trying to at least get minimum dependencies up so I can test out the functionality behind these *.py files in `ictf-framework`. The shebang at the top is `#!/usr/bin/env python2.7`so definately dealing with python 2.7 here. I have `pip` going and have laid in most of the dependencies, but what I run into now is: 
```
[root@bevan006 vmcreator]# ./create_vms.py
Traceback (most recent call last):
  File "./create_vms.py", line 16, in <module>
    import secrets
ImportError: No module named secrets
[root@bevan006 vmcreator]#
```
So I give it a `pip install secrets`:
```
[root@bevan006 vmcreator]# pip install secrets
Collecting secrets
  Could not find a version that satisfies the requirement secrets (from versions: )
No matching distribution found for secrets
```
No joy. That's odd on its own, since I know `secrets` is on PyPI.
```
[root@bevan006 vmcreator]# pip search secrets | grep -i 'secrets (1.0.2)'
secrets (1.0.2)                     - Scripts to manage LDAP users and change LDAP passwords
```
Okay then. While I meditate on that, I dive into the code a bit. In `create_vms.py` I see how `secrets` sort of gets called (I think?):
```
def status(game_hash, status_msg):
    logging.info("Status: %s", status_msg)
    print status_msg
    # Comment this out if running locally
    if status_msg in ['READY','CONFIRMED','PENDING','ERROR']:
        requests.post("http://ictf.cs.ucsb.edu/framework/ctf/status/"+game_hash+"/"+status_msg+"?secret="+secrets.API_SECRET)
```
This makes me suspect that `secrets` here is actually some sort of configuration file that defines things like default passwords, API passwords, etc.

---
**April 6th, 2017:** (Bradley Evans) Begin familiarization with code. Current objective is to get iCTF working as-is on an independent machine. Machine appears to need to run some form of Linux to execute the setup steps.

