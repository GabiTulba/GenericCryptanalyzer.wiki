---
title: AbstractBitShiftBox
summary: An AbstractBitShiftBox represents a generic box that transforms input in output by shifting bits around. 

---

# AbstractBitShiftBox



An [AbstractBitShiftBox]() represents a generic box that transforms input in output by shifting bits around.  [More...](#detailed-description)


`#include <abstractbitshiftbox.h>`

Inherits from [AbstractBox](Classes/classAbstractBox.md)

Inherited by [EBox](Classes/classEBox.md), [PBox](Classes/classPBox.md)

## Public Functions

|                | Name           |
| -------------- | -------------- |
| | **[AbstractBitShiftBox](Classes/classAbstractBitShiftBox.md#function-abstractbitshiftbox)**(size_t in_size, size_t out_size, const vector< pair< [AbstractBoxPtr](Files/abstractbox_8h.md#typedef-abstractboxptr), [Connection](Files/helpers_8h.md#typedef-connection) >> & dst_boxes, const vector< size_t > & bit_src) |
| | **[AbstractBitShiftBox](Classes/classAbstractBitShiftBox.md#function-abstractbitshiftbox)**(size_t in_size, size_t out_size, const vector< size_t > & bit_src)<br>similar to the previous constructor, but leaves `dst_boxes` empty  |
| virtual void | **[determine_next](Classes/classAbstractBitShiftBox.md#function-determine-next)**() override<br>since apply_transformation is a linear deterministic transformations, this will set `is_det` to `true` and `prob` to `1` |

## Protected Functions

|                | Name           |
| -------------- | -------------- |
| void | **[apply_transformation](Classes/classAbstractBitShiftBox.md#function-apply-transformation)**()<br>computes value of `out_bits` from `in_bits` and `bit_src` |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| vector< size_t > | **[bit_src](Classes/classAbstractBitShiftBox.md#variable-bit-src)** <br>an array which describes what bit from the input corresponds to each bit from the output  |

## Additional inherited members

**Public Functions inherited from [AbstractBox](Classes/classAbstractBox.md)**

|                | Name           |
| -------------- | -------------- |
| | **[AbstractBox](Classes/classAbstractBox.md#function-abstractbox)**(size_t in_size, size_t out_size, const vector< pair< [AbstractBoxPtr](Files/abstractbox_8h.md#typedef-abstractboxptr), [Connection](Files/helpers_8h.md#typedef-connection) >> & dst_boxes) |
| | **[AbstractBox](Classes/classAbstractBox.md#function-abstractbox)**(size_t in_size, size_t out_size)<br>similar to the previous constructor, but leaves `dst_boxes` empty  |
| void | **[add_dest](Classes/classAbstractBox.md#function-add-dest)**([AbstractBoxPtr](Files/abstractbox_8h.md#typedef-abstractboxptr) dst_box, [BitsRange](Classes/structBitsRange.md) out_range, [BitsRange](Classes/structBitsRange.md) in_range)<br>add_dest adds a new destination box for the output of the box to flow to  |
| const dynamic_bitset & | **[get_input](Classes/classAbstractBox.md#function-get-input)**()<br>getter for `in_bits` |
| const dynamic_bitset & | **[get_output](Classes/classAbstractBox.md#function-get-output)**()<br>getter for `out_bits` |
| size_t | **[input_size](Classes/classAbstractBox.md#function-input-size)**()<br>getter for the size of `in_bits` |
| size_t | **[output_size](Classes/classAbstractBox.md#function-output-size)**()<br>getter for the size of `out_bits` |
| bool | **[is_determined](Classes/classAbstractBox.md#function-is-determined)**()<br>getter for `is_det` |
| virtual void | **[set_input](Classes/classAbstractBox.md#function-set-input)**(dynamic_bitset<> bits, const [BitsRange](Classes/structBitsRange.md) & rng)<br>sets a subrange `rng` of the input to the value of `bits` |
| void | **[notify_all](Classes/classAbstractBox.md#function-notify-all)**()<br>notifies all the destination boxes after the output of the box is determined  |
| virtual void | **[reset_determination](Classes/classAbstractBox.md#function-reset-determination)**()<br>set the process to be undetermined by setting `is_det` to `false` |
| double | **[get_probability](Classes/classAbstractBox.md#function-get-probability)**()<br>get the probability of the current characteristic  |

**Protected Attributes inherited from [AbstractBox](Classes/classAbstractBox.md)**

|                | Name           |
| -------------- | -------------- |
| dynamic_bitset | **[in_bits](Classes/classAbstractBox.md#variable-in-bits)** <br>the bits that flow into the box  |
| dynamic_bitset | **[out_bits](Classes/classAbstractBox.md#variable-out-bits)** <br>the bits that flow out of the box  |
| vector< pair< [AbstractBoxPtr](Files/abstractbox_8h.md#typedef-abstractboxptr), [Connection](Files/helpers_8h.md#typedef-connection) > > | **[dst_boxes](Classes/classAbstractBox.md#variable-dst-boxes)** <br>describes how the `out_bits` flow from this box to other following boxes  |
| bool | **[is_det](Classes/classAbstractBox.md#variable-is-det)** <br>a boolean value that should be true if and only if at least one out of all possible outputs has been determined and returned  |
| double | **[prob](Classes/classAbstractBox.md#variable-prob)** <br>the probability of the box to output the currently determined state  |

**Friends inherited from [AbstractBox](Classes/classAbstractBox.md)**

|                | Name           |
| -------------- | -------------- |
| class | **[RoundFunction](Classes/classAbstractBox.md#friend-roundfunction)**  |


## Detailed Description

```cpp
class AbstractBitShiftBox;
```

An [AbstractBitShiftBox]() represents a generic box that transforms input in output by shifting bits around. 

**See**: 

  * [PBox](Classes/classPBox.md)
  * [EBox](Classes/classEBox.md)


More precisely, it takes a `vector<size_t> bit_src` as input and computes `out_bits[i] = in_bits[bit_src[i]]`

This class is an abstraction that encapsulates the functionality of both [PBox](Classes/classPBox.md) and [EBox](Classes/classEBox.md).


@inherits [AbstractBox](Classes/classAbstractBox.md)

## Public Functions Documentation

### function AbstractBitShiftBox

```cpp
AbstractBitShiftBox(
    size_t in_size,
    size_t out_size,
    const vector< pair< AbstractBoxPtr, Connection >> & dst_boxes,
    const vector< size_t > & bit_src
)
```


**Parameters**: 

  * **in_size** size of the input bits of this box 
  * **out_size** size of the output bits of this box 
  * **dst_boxes** output flow connections to following boxes 
  * **bit_src** an array used to compute `out_bits` from `in_bits`


**Precondition**: bit_source.size() == output_size 

### function AbstractBitShiftBox

```cpp
AbstractBitShiftBox(
    size_t in_size,
    size_t out_size,
    const vector< size_t > & bit_src
)
```

similar to the previous constructor, but leaves `dst_boxes` empty 

**Parameters**: 

  * **in_size** size of the input bits of this box 
  * **out_size** size of the output bits of this box 
  * **bit_src** an array used to compute `out_bits` from `in_bits`


**Precondition**: bit_source.size() == output_size 

### function determine_next

```cpp
virtual void determine_next() override
```

since apply_transformation is a linear deterministic transformations, this will set `is_det` to `true` and `prob` to `1`

**Reimplements**: [AbstractBox::determine_next](Classes/classAbstractBox.md#function-determine-next)


## Protected Functions Documentation

### function apply_transformation

```cpp
void apply_transformation()
```

computes value of `out_bits` from `in_bits` and `bit_src`

## Protected Attributes Documentation

### variable bit_src

```cpp
vector< size_t > bit_src;
```

an array which describes what bit from the input corresponds to each bit from the output 

-------------------------------

Updated on 2023-05-06 at 17:51:25 +0100