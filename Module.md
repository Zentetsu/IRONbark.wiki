
<a id="Module"></a>

# Module Object

```python
class Module()
```

Module class focused on communicate data with other modules.

<a id="Module.Module.__init__"></a>

## Constructor

```python
def __init__(name: str = None, file: str = None, silent: bool = False) -> None
```

Class constructor.

**Arguments**:

- `name` _str, optional_ - desired name for the module. Defaults to None.
- `file` _str, optional_ - path to load JSON file and construct module following is content. Defaults to None.
- `silent` _bool, optional_ - True -> will not print any error, False -> will print error. Defaults to False.


**Raises**:

- `IRONMultiInputError` - raise an error when value and path are both at None or initilalized

<a id="Module.Module.dumpJSON"></a>

## dumpJSON

```python
def dumpJSON(file: str) -> None
```

Save the module structure into a JSON file.

**Arguments**:

- `file` _str_ - path to the JSON file

<a id="Module.Module.addListener"></a>

## addListener

```python
def addListener(name: str) -> None
```

Add a Shared Memory Server.

**Arguments**:

- `name` _str_ - Shared Memory Name

<a id="Module.Module.delListener"></a>

## delListener

```python
def delListener(name: str) -> None
```

Remove a Shared Memory Server.

**Arguments**:

- `name` _[type]_ - Shared Memory name

<a id="Module.Module.addSender"></a>

## addSender

```python
def addSender(name: str, value: any = None, path: str = None) -> None
```

Add a Shared Memory Client.

**Arguments**:

- `name` _str_ - Shared Memory name
- `value` _[type], optional_ - value to share with the other module. Defaults to None.
- `path` _str, optional_ - path to load JSON file and share the data inside. Defaults to None.

<a id="Module.Module.delSender"></a>

## delSender

```python
def delSender(name: str) -> None
```

Remove a Shared Memory Client.

**Arguments**:

- `name` _str_ - Shared Memory name

<a id="Module.Module.getLSName"></a>

## getLSName

```python
def getLSName(listener: bool = True, sender: bool = True) -> list
```

Return al liste that contains name of sender and listener.

**Arguments**:

- `listener` _bool, optional_ - True -> will add listener names to the list. Defaults to True.
- `sender` _bool, optional_ - True -> will ad sender names to the list. Defaults to True.


**Returns**:

  [list, list]: list of sender and listener names

<a id="Module.Module.getValue"></a>

## getValue

```python
def getValue(name: str) -> any
```

Get value from a sender or a listener.

**Arguments**:

- `name` _str_ - name of the sender or listener


**Returns**:

- `[type]` - return data

<a id="Module.Module.setValue"></a>

## setValue

```python
def setValue(name: str, value: any) -> None
```

Update data.

**Arguments**:

- `name` _str_ - name of the sender or listener
- `value` _[type]_ - new value to assign

<a id="Module.Module.getLSAvailability"></a>

## getLSAvailability

```python
def getLSAvailability(listener: bool = False, sender: bool = False) -> list
```

Get the availability of each sender and listener.

**Arguments**:

- `listener` _bool, optional_ - True -> will add listener availability. Defaults to None.
- `sender` _bool, optional_ - True -> will add sender availability. Defaults to None.


**Returns**:

  [list, list]: list of the sender and listener availability

<a id="Module.Module.startModule"></a>

## startModule

```python
def startModule(name: str = None) -> None
```

Start senders and listeners.

**Arguments**:

- `name` _str, optional_ - if setted will launch only this one. Defaults to None.

<a id="Module.Module.stopModule"></a>

## stopModule

```python
def stopModule(name: str = None) -> None
```

Stop senders and listeners.

**Arguments**:

- `name` _str, optional_ - if setted will stop only this one. Defaults to None.

<a id="Module.Module.startRemote"></a>

## startRemote

```python
def startRemote(sender: bool, name: str = "") -> None
```

Start remote communication.

**Arguments**:

- `sender` _bool_ - True -> will start remote sender, False -> will start remote listener
- `name` _str, optional_ - name of the listener. Defaults to "".

<a id="Module.Module.stopRemote"></a>

## stopRemote

```python
def stopRemote(sender: bool, name: str = "") -> None
```

Stop remote communication.

**Arguments**:

- `sender` _bool_ - True -> will stop remote sender, False -> will stop remote listener
- `name` _str, optional_ - name of the listener. Defaults to "".

<a id="Module.Module.restartModule"></a>

## restartModule

```python
def restartModule(name: str = None) -> None
```

Restart senders and listeners.

**Arguments**:

- `name` _str, optional_ - if setted will restart only this one. Defaults to None.

<a id="Module.Module.__getitem__"></a>
