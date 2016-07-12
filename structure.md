class | type | dependece | resume | init in 
---|---|---|---|---
editor | main | extended from Observable | start the project | index
Observable | observable | | have function for publication of observers | editor
Key_Observer | observer | Module | starting moduls functions | editor
Combination_Observer | observer |  |  | editor
Key_Scope | singleton | free | have pressed hotkey | module_*
Module | singelton | free | system in which adding functions according keys, hotkeys | Key_Observer
Symbol | singelton | free | giving access for curent pressed symbol that taking from "symbol buffer" | module_*
Divider | custom class | free | have functions that helps with separation  or concatanation of content | module_*
Director | custom class | free | have functions that helps with manipulation with editors elements | module_*
Char_Class_Generator | builder |  | generating class for element with text child | module_*
Module_* | custom_function | Module | actions according pressed buttons | Module

 


