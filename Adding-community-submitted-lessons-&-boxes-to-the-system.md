Community-made lessons and boxes can be found at [HaccTheHub_Lessons](https://github.com/J4FSec/HaccTheHub_Lessons)

To import a lesson (we'll be using `nmap_basics` for the example) to the system, do the followings.

Open up the `lessons` folder and locate the .yml file with the lesson name. For this example, it's `nmap_basics.yml`.

```yml
lessons:
    - name: "nmap_basics"
      displayname: "Learn nmap Basics"
      description: "nmap"
      objective: "Gasp the basic of nmap and it's usage"
      prerequisites: "Familiar with basic UNIX command line"
      boxes:
          - "vlos"
          - "nmap_target"

boxes:
    - name: "vlos"
      displayname: "VL Operating System"
      image: "cu64/vlos"
      tag: "latest"
      ports:
          - host: 9020
            src: 8080
            prot: "tcp"
          - host: 9021
            src: 5900
            prot: "tcp"
    - name: "nmap_target"
      displayname: "Nmap Target"
      image: "cu64/nmap_target"
      tag: "latest"
```

Add the missing items from `lessons` and `boxes` to the `index.yml` file inside the `HaccTheHub/backend` folder.

For example, if that index file is missing the `nmap_target` box and the `nmap_basics` lesson, you'd need to paste this
```yml
    - name: "nmap_basics"
      displayname: "Learn nmap Basics"
      description: "nmap"
      objective: "Gasp the basic of nmap and it's usage"
      prerequisites: "Familiar with basic UNIX command line"
      boxes:
          - "vlos"
          - "nmap_target"
```
under the pre-existing `lessons` section and this
```yml
     - name: "nmap_target"
      displayname: "Nmap Target"
      image: "cu64/nmap_target"
      tag: "latest"
```
under the `boxes` section. Save the file when done.

Next up, enter the `HaccTheHub/backend/lessons` folder and download the `.md` file found in the same folder as the `.yml` file. This should include all the instructions on how to complete the lesson and such.

There's no need to restart the backend / API when making these changes.