## Classes

<dl>
<dt><a href="#Editor">Editor</a> ⇐ <code><a href="#Observable">Observable</a></code></dt>
<dd><p>this class is creating editor object</p>
</dd>
<dt><a href="#Editor">Editor</a></dt>
<dd></dd>
<dt><a href="#Char_Class_Generator">Char_Class_Generator</a></dt>
<dd></dd>
<dt><a href="#Observable">Observable</a></dt>
<dd></dd>
<dt><a href="#Key_Observer">Key_Observer</a></dt>
<dd></dd>
<dt><a href="#Key_Scope">Key_Scope</a></dt>
<dd></dd>
<dt><a href="#Module">Module</a></dt>
<dd></dd>
<dt><a href="#Divider">Divider</a></dt>
<dd></dd>
</dl>

## Objects

<dl>
<dt><a href="#Char_Class_Generator">Char_Class_Generator</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Observable">Observable</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Key_Observer">Key_Observer</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Key_Scope">Key_Scope</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Module">Module</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#Divider">Divider</a> : <code>object</code></dt>
<dd></dd>
<dt><a href="#backspace">backspace</a> : <code>object</code></dt>
<dd><p>this module need to emulate &quot;backspase&quot; key features</p>
</dd>
</dl>

<a name="subscribe"></a>

## ~subscribe(observer)
for subscribing observers

**Kind**: inner function  
**Access:** public  
**Mamberof**: Observable  

| Param | Type | Description |
| --- | --- | --- |
| observer | <code>Object</code> | object wich containe observer instans |

<a name="Editor"></a>

## Editor ⇐ <code>[Observable](#Observable)</code>
this class is creating editor object

**Kind**: global class  
**Extends:** <code>[Observable](#Observable)</code>  
**Version**: 1.0.0  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  

* [Editor](#Editor) ⇐ <code>[Observable](#Observable)</code>
    * [.editor_name](#Editor+editor_name)
    * [.container](#Editor+container)
    * [.work_space](#Editor+work_space)
    * [.symbol_buffer](#Editor+symbol_buffer)
    * [.console](#Editor+console)
    * [.line](#Editor+line)
    * [.current_line](#Editor+current_line)
    * [new Editor(className)](#new_Editor_new)

<a name="Editor+editor_name"></a>

### editor.editor_name
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+container"></a>

### editor.container
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+work_space"></a>

### editor.work_space
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+symbol_buffer"></a>

### editor.symbol_buffer
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+console"></a>

### editor.console
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+line"></a>

### editor.line
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+current_line"></a>

### editor.current_line
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="new_Editor_new"></a>

### new Editor(className)

| Param | Type | Description |
| --- | --- | --- |
| className | <code>String</code> | class of div wich containe spoiler child elements. |

**Example**  
```js
var spoiler = new Spoiler('spoiler','opened', 1);
```
<a name="Editor"></a>

## Editor
**Kind**: global class  

* [Editor](#Editor)
    * [.editor_name](#Editor+editor_name)
    * [.container](#Editor+container)
    * [.work_space](#Editor+work_space)
    * [.symbol_buffer](#Editor+symbol_buffer)
    * [.console](#Editor+console)
    * [.line](#Editor+line)
    * [.current_line](#Editor+current_line)
    * [new Editor(className)](#new_Editor_new)

<a name="Editor+editor_name"></a>

### editor.editor_name
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+container"></a>

### editor.container
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+work_space"></a>

### editor.work_space
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+symbol_buffer"></a>

### editor.symbol_buffer
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+console"></a>

### editor.console
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+line"></a>

### editor.line
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="Editor+current_line"></a>

### editor.current_line
**Kind**: instance property of <code>[Editor](#Editor)</code>  
**Access:** public  
<a name="new_Editor_new"></a>

### new Editor(className)

| Param | Type | Description |
| --- | --- | --- |
| className | <code>String</code> | class of div wich containe spoiler child elements. |

**Example**  
```js
var spoiler = new Spoiler('spoiler','opened', 1);
```
<a name="Char_Class_Generator"></a>

## Char_Class_Generator : <code>object</code>
**Kind**: global namespace  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  
**Example**  
```js
class_generator
						.setPrefix('wet-')
						.mainClass(data.symbol_buffer[index].value)
						.space()
						.subClass(data.symbol_buffer[index].value)
						.generate() 
```
<a name="Char_Class_Generator"></a>

## Char_Class_Generator
**Kind**: global class  
<a name="mainClass"></a>

## ~mainClass(user_char)
adding main class

**Kind**: inner function  
**Access:** public  
**Mamberof**: Char_Class_Generator  

| Param | Type | Description |
| --- | --- | --- |
| user_char | <code>String</code> | char from cher buffer |

<a name="subClass"></a>

## ~subClass(user_char)
adding subclass to main

**Kind**: inner function  
**Access:** public  
**Mamberof**: Char_Class_Generator  

| Param | Type | Description |
| --- | --- | --- |
| user_char | <code>String</code> | char from cher buffer |

<a name="setPrefix"></a>

## ~setPrefix(user_prefix)
setting prefix, which will be adding to every class

**Kind**: inner function  
**Access:** public  
**Mamberof**: Char_Class_Generator  

| Param | Type | Description |
| --- | --- | --- |
| user_prefix | <code>String</code> | prefix for class |

<a name="space"></a>

## ~space()
addpace between classes

**Kind**: inner function  
**Access:** public  
**Mamberof**: Char_Class_Generator  
<a name="generate"></a>

## ~generate()
builder function

**Kind**: inner function  
**Access:** public  
**Mamberof**: Char_Class_Generator  
<a name="Observable"></a>

## Observable : <code>object</code>
**Kind**: global namespace  
**Example**  
```js
this.subscribe({some observer});
```
<a name="Observable"></a>

## Observable
**Kind**: global class  
<a name="unsubscribe"></a>

## ~unsubscribe(observer)
for unsubscribing observers

**Kind**: inner function  
**Access:** public  
**Mamberof**: Observable  

| Param | Type | Description |
| --- | --- | --- |
| observer | <code>Object</code> | object wich containe observer instans |

<a name="publish"></a>

## ~publish(data, counter)
calling observers constructors

**Kind**: inner function  
**Access:** public  
**Mamberof**: Observable  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Object</code> | some objects collection to do some actions with |
| counter | <code>int</code> | index of sub object in data collection |

<a name="Key_Observer"></a>

## Key_Observer : <code>object</code>
**Kind**: global namespace  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>[Editor](#Editor)</code> | getting main object |
| scope | <code>[Key_Scope](#Key_Scope)</code> | key map singelton |
| index | <code>int</code> | index of current active editor element |
| event | <code>event</code> | object that contain event data |
| condition | <code>String</code> | condition of key: pressed or released |

<a name="Key_Observer"></a>

## Key_Observer
**Kind**: global class  
<a name="Key_Scope"></a>

## Key_Scope : <code>object</code>
**Kind**: global namespace  
**Version**: 1.0.0  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  
**Example**  
```js
var key_scope = Key_Scope.getInstance();
```
<a name="Key_Scope"></a>

## Key_Scope
**Kind**: global class  
<a name="keyDown"></a>

## ~keyDown(e)
catching code frome event and adding it to key map, on some action

**Kind**: inner function  
**Access:** public  
**Mamberof**: Key_Scope  

| Param | Type | Description |
| --- | --- | --- |
| e | <code>object</code> | event which contain code of pressed button |

<a name="keyUp"></a>

## ~keyUp(e)
catching code frome event and removing it to key map, on some action

**Kind**: inner function  
**Access:** public  
**Mamberof**: Key_Scope  

| Param | Type | Description |
| --- | --- | --- |
| e | <code>object</code> | event which contain code of pressed button |

<a name="getKeyMap"></a>

## ~getKeyMap() ⇒ <code>Array</code>
return key map

**Kind**: inner function  
**Returns**: <code>Array</code> - - key map content  
**Access:** public  
**Mamberof**: Key_Scope  
<a name="getStringKeyMap"></a>

## ~getStringKeyMap() ⇒ <code>String</code>
return key map like a string

**Kind**: inner function  
**Returns**: <code>String</code> - - key map content  
**Access:** public  
**Mamberof**: Key_Scope  
<a name="clearKeyMap"></a>

## ~clearKeyMap()
refreshing key map

**Kind**: inner function  
**Access:** public  
**Mamberof**: Key_Scope  
<a name="Module"></a>

## Module : <code>object</code>
**Kind**: global namespace  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  
**Example**  
```js
Module.getInstance().modules_name = function(options)
                    {
                        // some code
                    }

                    var module = new Module.getInstance();
                    module.addFunction('8', 'modules_name');
```
<a name="Module"></a>

## Module
**Kind**: global class  
<a name="addFunction"></a>

## ~addFunction(key_combination, function_name)
this method need for adding new functions and hotkeys for them

**Kind**: inner function  
**Access:** public  
**Mamberof**: Module  

| Param | Type | Description |
| --- | --- | --- |
| key_combination | <code>String</code> | string of the key combination |
| function_name | <code>String</code> | function which will be added to a module |

<a name="dump"></a>

## ~dump() ⇒ <code>Array</code>
list of all hotkeys and functions

**Kind**: inner function  
**Returns**: <code>Array</code> - - array of hotkeys and functions  
**Access:** public  
**Mamberof**: Module  
<a name="runFunction"></a>

## ~runFunction(combination)
this function initializing the function according pressed hotkey

**Kind**: inner function  
**Access:** public  
**Mamberof**: Module  

| Param | Type | Description |
| --- | --- | --- |
| combination | <code>String</code> | combination of keys converted to a string |

<a name="setOptions"></a>

## ~setOptions(user_options)
adding arguments before function will be initialized

**Kind**: inner function  
**Access:** public  
**Mamberof**: Module  

| Param | Type | Description |
| --- | --- | --- |
| user_options | <code>Array</code> | array of arguments for function |

<a name="Divider"></a>

## Divider : <code>object</code>
**Kind**: global namespace  
**Version**: 1.0.0  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  
**Example**  
```js
word.innerHTML = divider.concat(word);
```
<a name="Divider"></a>

## Divider
**Kind**: global class  
<a name="divide"></a>

## ~divide(word) ⇒ <code>String</code>
separating word to a single characters in container

**Kind**: inner function  
**Returns**: <code>String</code> - - string with html code that containe separated characters  
**Mamberof**: Divider  

| Param | Type | Description |
| --- | --- | --- |
| word | <code>Object</code> | container that contain string with word that must be exploded |

<a name="concat"></a>

## ~concat(word) ⇒ <code>String</code>
joining all separate characters to a one string

**Kind**: inner function  
**Returns**: <code>String</code> - - string with word  
**Mamberof**: Divider  

| Param | Type | Description |
| --- | --- | --- |
| word | <code>Object</code> | container that contain separated characters with word that must be exploded |

<a name="backspace"></a>

## backspace : <code>object</code>
this module need to emulate "backspase" key features

**Kind**: global namespace  
**Author:** Ivan Kaduk  
**License**: cc-by-nc-sa 4.0  
**Copyright**: Ivan Kaduk 2016.  
