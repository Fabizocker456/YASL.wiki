## YASL wiki
YASL is a (kinda) new programming language, based on NodeJS and YAML

#### Setup
Before using YASL, please familiarize yourself with the YAML layout options and data types.

##### 1. Requirements
- This repo (or at least the js files)
- A working NodeJS and NPM (both latest version, if possible, both in `PATH`)
- A shell that allows running `node` and `npm`

##### 2. Setup
- Run `npm install`
  - You may skip this step if you have `chalk` and `js-yaml` installed globally

##### 3. Usage
- do `node path/to/main/folder path/to/yaml/file` to run a YAML file with YASL
  - unless further specified, all paths are relative
  - omitting `path/to/yaml/file` will result in a file named `main.yml` to get executed