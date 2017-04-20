# Project Journal

**April 20th, 2017:** (Bradley Evans) So I discovered a pull request in the original iCTF repository hosted by UCSB SecLab ( https://github.com/ucsb-seclab/ictf-framework/pull/17 ). Seems that someone wrote up a way to generate VMs locally, so I'm testing it. Problem now is that I do not have a "base VM" image as was originally used in the competition (the links are old and broken). 

So what to do now? From context (the README.md in the pull request's vmcreator/ directory) it seems that the "base VM" is simply some sort of basic Ubuntu install. Since the originals are not available, I should be able to roll a basic Ubuntu .vbox and test it in the configuration. My next question is how the VM is provisioned. I'm sure I'll find clues in the python code.

Each game appears to get provisioned with services starting with a JSON file. Here's an example that was included in the new code.
```
  1 {"num_services": 2,
  2  "name": "iCTF",
  3  "services": [
  4  {"service_name": "service_1"},
  5  {"service_name": "service_2"}
  6  ],
  7  "sudo": true,
  8  "teams": [{
  9    "password": "pass1",
 10    "name": "team1"},
 11  { "password": "pass2",
 12    "name": "team2"},
 13  {"password": "pass3",
 14    "name": "team3"}]}
```
Pretty straightforward. How are these variables referenced elsewhere? In `create_vms.py`:
```
 36     try:
 37         game = args.game
 38         logging.debug("Game description JSON: {}".format(game))
 39         status(game_hash, "Started creating VMs", args.remote)
 40
 41         assert re.match(r'[a-zA-Z0-9]+\Z', game_hash)
 42         status(game_hash, "PENDING", args.remote)
 43
 44         game_name = game['name']
 45         assert re.match(r'[a-zA-Z0-9 _-]+\Z', game_name)
 46         teams = game['teams']
 47         services = [s['service_name'] for s in game['services']]
 48         sudo = game.get('sudo', False)
 49
 50         logging.info("Game name: {}".format(game_name))
 51         logging.info("Teams: {}".format(teams))
 52         logging.info("Services: {}".format(services))
 53         assert game['num_services'] == len(game['services'])
 54         assert game['num_services'] == len(services)
```
Okay. So now what? I guess there are some services listed in `services/`, but I'm still not really sure how the provisioning mechanism works. It looks like `create_vms.py` calls a function in `vm.py` (in the same directory), so lets look at that.
```
 76         status(game_hash,
 77                "Setting up the services for Team {}".format(team_id), remote)
 78         for service_name in services:
 79             package_name = re.split('ictf-20[\d]+-', service_name)[1]
 80             assert re.match(r'[a-zA-Z0-9_-]+\Z', service_name)
 81             mountdir_install_deb(mntdir,
 82                                  '/ictf/services/{}/{}_0.1_i386.deb'.format(service_name, package_name))
 83
 84         status(game_hash, "Finalizing the VM for Team {}".format(team_id),
 85                remote)
 86         mountdir_end_config(mntdir)
 87         subprocess.call(["sudo", "umount", '{}/dev'.format(mntdir)])
 88         guestunmount(mntdir, guestmount_pidfile)
 89     except:
 90         subprocess.call(["sudo", "umount", "-l", '{}/dev'.format(mntdir)])
 91         # Do it in the background, in case it blocks
 92         subprocess.Popen(["sudo", "guestunmount", mntdir])
 93         raise
```
Ah. Okay. So it seems to want to look for a .deb file located at `services/service_name/service_name_0.1_i386.deb`. There are some .deb files in the services/ directory (and not in the path described) but at least we're moving forward.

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

