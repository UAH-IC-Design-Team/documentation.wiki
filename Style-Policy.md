# Style Policy
The following document outlines the style policy for all UAH-IC-Design-Team projects. 

## Verilog

### Whitespace
Verilog does not have a single whitespace standard, so the Xilinx standard shall be adopted. 
The Xilinx Verilog standard appears to be four spaces fully expanded per tab. 
Vim configuration for the Xilinx Verilog white space standard.
```vim
setlocal tabstop=4
setlocal expandtab
setlocal smarttab
setlocal shiftwidth=4
setlocal softtabstop=4
```

## Schematics

### Transistor Choice
- For all FET transistors, only use transistors with the bulk explicitly exposed in the schematic. 

## Source Control

### Branch
#### Permanent Branches
- **master** branch is the current stable branch. Only dev branch may be merged into master. In early development master will be empty.
- **dev** branch is the current working root branch. All feature and bug branches will be taken from dev and merged into dev.

#### Transitory Branches
Naming convention:
```
type/short-description-of-the-branch
```
Naming convention examples:
```
feature/special-type-of-ota
bug/increase-special-ota-gain
mt/examine-bandwidth-of-ota
```
There are three types of transitory branches:
- **feature** branches are for any new development. For example, if a new OTA is needed, a branch for developing the OTA will be made. 
- **bug** branches are used for correcting issues on features already created. For example, if the OTA in the previous example needed more gain, a bug branch would be created for increasing the gain, the gain increased, and then the branch merged into dev. 
- **Your Initials** are branches used as the highest level of transitory testing in development or for your own playground. They may come from dev, feature or bug branches, but may *only* be merged into feature or bug branches. It is inadvisable to branch from another developer's personal branches. 

All transitory branches will be maintained until release. That is, when merged into dev, do not delete the branch. Upon release, all transitory branches for that release will be cleaned. 

### Commit
General guidelines for commit:
- Commit messages should be 1-2 sentences or phrases describing what was accomplished in the commit. 
- It is a generally good idea to commit often because it provides a point to return to in the event a tool breaks or crashes.

### Pull Requests
- Pull requests should be named the same as the branch. 
- A reviewer other than yourself should be assigned. 
- All feature and bug branches must be merged into dev.
- The only branch that may be merged into master is dev. 
- All personal, initialed branches, must be (if needed) merged into a feature or bug branch only.
- Do not delete the branch after a pull request.


