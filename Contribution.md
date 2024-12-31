<link rel="stylesheet" href="style.css">

# Want To Contribute?

## File Formatting:

### **General**
- **Indentation:** 4 Spaces  
- **Style:** [K&R Style](https://en.wikipedia.org/wiki/Indentation_style#K&R_style)  
- **End of Files:** Leave one empty line at the end of files.  
- **Macros:** Use [CBA Macros](https://github.com/CBATeam/CBA_A3/blob/master/addons/main/script_macros_common.hpp).  
- **Event System:**  
  - Use the **CBA event system** with **CBA preInit** for issuing local/server/global commands.  
  - **Do not use `remoteExec`.**  
- **Scheduler Environment:**  
  - Try to stay in the [unscheduled environment](https://community.bistudio.com/wiki/Scheduler#Unscheduled_Environment).

---

### **File Naming Conventions**

#### **cpp | hpp | inc | arma header**
- **Naming Style:**  
  - PascalCase + snake_case  
  - Example: `MyClassNameHere_01`

#### **SQF**
- **Naming Style:**  
  - camelCase + snake_case  
  - Example: `myVariableNameHere_01`

---

### **Pull Requests**
- **Branching Rules:**  
  - All **Pull Requests** must target the `develop` branch.  
  - Any attempts to PR to the `main` branch will be **denied**.