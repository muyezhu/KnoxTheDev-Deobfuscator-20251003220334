# RemapperTransformer Package Preservation Feature

## Overview

The `RemapperTransformer` now supports an option to preserve the original package structure of classes instead of flattening them to the root directory.

## Usage Examples

### Default Behavior (Package Flattening)
```java
// Original behavior - classes are renamed and flattened to root package
RemapperTransformer transformer = new RemapperTransformer();
// Results in: class_0, class_1, class_2, etc. (no packages)
```

### Package Structure Preservation
```java
// New behavior - preserve original package structure
RemapperTransformer transformer = new RemapperTransformer(true);
// Results in: com/example/class_0, com/example/class_1, etc. (packages preserved)
```

### Advanced Usage with Custom Predicates
```java
// Preserve packages with custom filtering
RemapperTransformer transformer = new RemapperTransformer(
    className -> !className.startsWith("java/"),  // Class predicate
    methodName -> !methodName.startsWith("get"),  // Method predicate  
    fieldName -> !fieldName.startsWith("_"),      // Field predicate
    true                                          // Preserve packages
);
```

## Before and After Comparison

### Original Behavior (preservePackageStructure = false)
```
Input:  com/example/MyClass.class
Output: class_0.class (flattened to root)
```

### New Behavior (preservePackageStructure = true)  
```
Input:  com/example/MyClass.class
Output: com/example/class_0.class (package preserved)
```

## Implementation Details

- When `preservePackageStructure` is `false` (default): Classes are renamed to `class_N` and moved to root package
- When `preservePackageStructure` is `true`: Classes are renamed to `class_N` but keep their original package path
- Method and field renaming behavior remains unchanged regardless of this setting
- The feature maintains backward compatibility - existing code will continue to work as before