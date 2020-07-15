# Principles
- Data is stored as key-value pairs. Key is always a string, value is always a string too.
- `open` and `close` function names might be slightly misleading. Actual file read doesn't happen until you call the `read` function, and write does not happen until you call `write` function. `set`, `get` and similar functions perform their actions purely in RAM.

# Usage Examples
## Writing data to a file

```
private _fileName = "test.txt";
  
[_fileName] call filext_fnc_open;
 
[_fileName, "Name", "Cpt Miller"] call filext_fnc_set; 
[_fileName, "Weapon", "MX Marksman Rifle"] call filext_fnc_set; 
 
[_fileName] call filext_fnc_write; // Actual write to file
[_fileName] call filext_fnc_close;
```

## Reading data from a file
```
private _fileName = "test.txt";
  
[_fileName] call filext_fnc_open;
[_fileName] call filext_fnc_read; // Actual read from the file
 
private _name = [_fileName, "Name"] call filext_fnc_get; 
private _weapon = [_fileName, "Weapon"] call filext_fnc_get; 
 
[_fileName] call filext_fnc_close;

[_name, _weapon]
```

# SQF functions