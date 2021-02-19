# EventWriter (`EventWriter.hpp`)
## Build
A good build command is: `cl /W4 /EHsc /std:c++17 *.cpp /link User32.lib` as this header requires `User32.lib` to be linked. Due to it being a header, you **should not compile it**.
## API
### General
#### `InputEvent(DWORD type, DWORD flag)`
Used to send 1 input of generally `INPUT_MOUSE` type. Generally should not be used by a user.
#### `InputEvent(DWORD type, WORD VK, DWORD flag)`
Used to send 1 input of generally `INPUT_KEYBOARD` type, where the key is released. Generally should not be used by a user.
#### `InputEvent(DWORD type, WORD VK)`
Used to send 1 input of generally `INPUT_KEYBOARD` type, where the key is pressed. Generally should not be used by a user.
### Mouse
#### Helpers
##### `MouseEvent(DWORD flag)`
Translates into a call to `InputEvent` in order to perform the `flag` mouse event. Generally should not be used by a user.
##### `roundl(DWORD value)`
Fast round function to be used by `MoveCursor*` helpers. Generally should not be used by a user.
##### `MoveCursorLinear(LONG x, LONG y, DWORD steps, DWORD milliseconds)`
Linearly moves the cursor from its current position to the given `x` and `y` in the provided number of steps. Relies on double-precision floating point arithmetic and can be set to `Sleep` in between each step as an additional slow-down. Generally should not be used by a user.
#### `MoveType`
Contains the different types of movements for the cursor to take. The types are listed below:
- `LINEAR` &ndash; Linearly moves from the start to the end with no easing.
#### `LeftDown()`
Presses the left mouse button.
#### `LeftUp()`
Releases the left mouse button.
#### `RightDown()`
Presses the right mouse button.
#### `RightUp()`
Releases the right mouse button.
#### `LeftClick(DWORD milliseconds = 0)`
Presses the left mouse button and then releases it after the number of milliseconds provided if it is nonzero.
#### `RightClick(DWORD milliseconds = 0)`
Presses the right mouse button and then releases it after the number of milliseconds provided if it is nonzero.
#### `MoveCursor(LONG x, LONG y, DWORD steps, MoveType type, DWORD milliseconds = 0)`
If the number of steps is zero, translates into a [`SetCursorPos`](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setcursorpos) call. Else, looks at `type` to determine which helper to call and calls it, forwarding all of the passed parameters except `type`.
### Keyboard
#### Helpers
##### `KeyboardEvent(WORD VK, DWORD flag)`
Translates into a call to `InputEvent` in order to perform the `flag` keyboard event. Generally should not be used by a user.
##### `KeyboardEvent(WORD VK)`
Translates into a call to `InputEvent`. Generally should not be used by a user.
##### `roundl(DOUBLE value)`
Presently unused, possibly to be deprecated.
#### `KeyDown(WORD VK)`
Presses the given key, `VK` using Microsoft's [virtual-key-codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).
#### `KeyUp(WORD VK)`
Releases the given key, `VK` using Microsoft's [virtual-key-codes](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).
#### `KeyDown(char key)`
Converts `key` into a `WORD` in association with its *virtual-key-code*. Then calls `KeyDown(key)`.
#### `KeyUp(char key)`
Converts `key` into a `WORD` in association with its *virtual-key-code*. Then calls `KeyUp(key)`.
#### `KeyDown(int key, DWORD milliseconds = 0)`
Converts each digit of `key` into a `char` and calls `KeyDown(key)`. If `milliseconds` is nonzero, sleeps for `milliseconds` in between the depression of every digit.
#### `KeyUp(int key, DWORD milliseconds = 0)`
Converts each digit of `key` into a `char` and calls `KeyUp(car key)`. If `milliseconds` is nonzero, sleeps for `milliseconds` in between the release of every digit.
#### `KeyDown(const char* keys, DWORD milliseconds = 0)`
Calls `KeyDown(key)` on each `char` in `keys`. Sleeps for `milliseconds` between each call if `milliseconds` is nonzero.
#### `KeyUp(const char* keys, DWORD milliseconds = 0)`
Calls `KeyUp(key)` on each `char` in `keys`. Sleeps for `milliseconds` between each call if `milliseconds` is nonzero.
#### `KeyType(char key, DWORD milliseconds = 0)`
Calls `KeyDown(key)`, if `milliseconds` is nonzero, sleeps for `milliseconds` and finally calls `KeyUp(key)`.
#### `KeyType(int key, DWORD milliseconds = 0)`
Coverts each digit in `key` to a `char` and calls `KeyType(key, milliseconds)` for each digit in `key`. If `milliseconds` is nonzero, sleeps for `milliseconds` in between each call to `KeyType(key, milliseconds)`.
#### `KeyType(const char* word, DWORD milliseconds = 0)`
Calls `KeyType(key, milliseconds)` for each character in `word`. If `milliseconds` is nonzero, sleeps for `milliseconds` in between each call to `KeyType(key, milliseconds)`.
## Changes to Make
- [ ] Add more `MoveTypes` like `eased`, `natural`, `gaussian`, etc.
- [ ] Convert `KeyDown(int key, DWORD milliseconds = 0)`, `KeyUp(int key, DWORD milliseconds = 0)`, `KeyDown(const char* keys, DWORD milliseconds = 0)`, `KeyUp(const char* keys, DWORD milliseconds = 0)`, `KeyType(char key, DWORD milliseconds = 0)`, `KeyType(int key, DWORD milliseconds = 0)`, and `KeyType(const char* word, DWORD milliseconds = 0)` into batch input operations as can be seen [in this example](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput#example). This *could* improve performance and is probably more compliant to the Microsoft API.