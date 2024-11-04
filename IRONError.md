<a id="IRONError"></a>

# IRONMultiInputError Objects

```python
class IRONMultiInputError(Exception)
```

Exception raised when both name and file are either None or initialized.

<a id="IRONError.IRONMultiInputError.__init__"></a>

## Constructor

```python
def __init__(message: str = "name xor file must be None.") -> None
```

Initialize the exception.

<a id="IRONError.IRONNameExist"></a>

## IRONNameExist Objects

```python
class IRONNameExist(Exception)
```

Exception raised when a name already exists.

<a id="IRONError.IRONNameExist.__init__"></a>

## Constructor

```python
def __init__(name: str, message: str = " already exist.") -> None
```

Initialize the exception.

<a id="IRONError.IRONNameNotExist"></a>

## IRONNameNotExist Objects

```python
class IRONNameNotExist(Exception)
```

Exception raised when a name does not exist.

<a id="IRONError.IRONNameNotExist.__init__"></a>

## Constructor

```python
def __init__(name: str, message: str = " doesn't exist.") -> None
```

Initialize the exception.

<a id="IRONError.IRONKeyMissing"></a>

## IRONKeyMissing Objects

```python
class IRONKeyMissing(Exception)
```

Exception raised when a key is missing in the JSON file.

<a id="IRONError.IRONKeyMissing.__init__"></a>

## Constructor

```python
def __init__(message: str = "Key missing in JSON file.") -> None
```

Initialize the exception.

<a id="IRONError.IRONSenderListenerEmpty"></a>

## IRONSenderListenerEmpty Objects

```python
class IRONSenderListenerEmpty(Exception)
```

Exception raised when both sender and listener are empty.

<a id="IRONError.IRONSenderListenerEmpty.__init__"></a>

## Constructor

```python
def __init__(message: str = "Sender and Listener are empty.") -> None
```

Initialize the exception.
