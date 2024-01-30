Here's an alternative to using branches if you're concerned about by mistake pushing bad commits and/or changes to the ports repo using two separate repos, one **dev** and one **commit**.

## Legend
* Tracked file(s)  
  Files that git is already aware of (exiting files in a repo)
* Cached file(s)  
  Files that are to be added or in some cases files that are to be updated (if `git add` is used)

## Create a dev repo
This is where you do all work/development/testing and generating patches with commits for upstreaming.  
For the sake of simplicity let's use `/usr/ports`

`git clone https://git.FreeBSD.org/ports.git /usr/ports`  
While it mainly affects initial pull (download) https://codeberg.org/FreeBSD/freebsd-ports.git is a lot faster for me

## Basic commands

Initially there will be 3 commands you need to care about (high-level commands (porcelain) as git documentation refers them as) for the dev repo and a few variants:  
`git diff`  
`git diff --cached`  
`git add .`  
`git add <MyNewFile>`  
`git reset --hard HEAD`  

* `git diff`  
   Generates a "friendly" patch which also works with the built-in patch utiity.  
   It will **not** work if you've executed `git add` to add new files.  
* `git diff --cached`  
   Will only work (as you'd expect it work) if you've executed `git add` to add files / directories  
   It can also generate git specific patches that moves files around however `patch` in base will ignore such operations  
* `git add .`  
   Will add and update all files including subdir(s) in current path   
   **Strongly** recommend is that you do not make a habit of using it in root dir simply because you're likely to add files unintentionally   especially if you're working on multiple ports, only use it in a specific port directory.
   It'll also ignore any changes you've done to existing files outside the path so you need to add those as well, see [Example 2](#example-2).
   If you added a file by mistake you can also remove it from that cache by removing the file and executing `git add .`.
* `git add <MyNewFile>`  
   Despite its name it actually does two things, add a specific file to your cache **or** update an existing one if you've executed `git add` earlier.
* `git reset --hard HEAD`  
   Will reset any changes made to tracked files and ones in your cache, it will not however remove or reset files that you have in a directory but not added by `git add`.  

### Caution: 
   While git in general is pretty smart it will not track updates in files you've added using `git add`. In that case you need to execute `git add .` or  `git add <MyNewFile>` again to update the cache.

## Create a commit repo
To be added

# Examples

## Example 1

Update port with existing files and/or remove existing ones

```
cd /usr/ports/multimedia/musicpuff
...
rm -rf files
git diff > /home/jigglypuff/musicpuff-port.patch
```

## Example 2

New port (with Makefile etc already created)

``` 
cd /usr/ports/multimedia/musicpuff
git add .
cd ..
git add Makefile
git diff --cached > /home/jigglypuff/musicpuff-port.patch
```