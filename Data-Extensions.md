```swift
/// Initialize data with secure random numbers.
///
/// - Parameter count: The number of random bytes.
init (randomWith count : Int)

/// Append data to this instance, creating a new `Data` instance.
///
/// - Parameter data: The `Data` instance to be appended.
/// - Returns: The combined data.
func appending(_ data : Data) -> Data
```