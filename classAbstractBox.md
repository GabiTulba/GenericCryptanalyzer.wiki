An [AbstractBox]() represents an abstract idea of a block cipher component such as a Pbox, Sbox, Xor, Addition, etc. A cipher is composed of multiple such `boxes` that communicate with each other through connections. 


`#include <abstractbox.h>`

Inherited by [AbstractBitShiftBox](Classes/classAbstractBitShiftBox.md), [IdentityBox](Classes/classIdentityBox.md), [SBox](Classes/classSBox.md), [XorBox](Classes/classXorBox.md)

## Public Functions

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
| virtual void | **[determine_next](Classes/classAbstractBox.md#function-determine-next)**() =0<br>method to determine the next best output sorted by probabilities, if all possible outputs have been determined, `is_det` will be set to `true` |
| virtual void | **[reset_determination](Classes/classAbstractBox.md#function-reset-determination)**()<br>set the process to be undetermined by setting `is_det` to `false` |
| double | **[get_probability](Classes/classAbstractBox.md#function-get-probability)**()<br>get the probability of the current characteristic  |

## Protected Attributes

|                | Name           |
| -------------- | -------------- |
| dynamic_bitset | **[in_bits](Classes/classAbstractBox.md#variable-in-bits)** <br>the bits that flow into the box  |
| dynamic_bitset | **[out_bits](Classes/classAbstractBox.md#variable-out-bits)** <br>the bits that flow out of the box  |
| vector< pair< [AbstractBoxPtr](Files/abstractbox_8h.md#typedef-abstractboxptr), [Connection](Files/helpers_8h.md#typedef-connection) > > | **[dst_boxes](Classes/classAbstractBox.md#variable-dst-boxes)** <br>describes how the `out_bits` flow from this box to other following boxes  |
| bool | **[is_det](Classes/classAbstractBox.md#variable-is-det)** <br>a boolean value that should be true if and only if at least one out of all possible outputs has been determined and returned  |
| double | **[prob](Classes/classAbstractBox.md#variable-prob)** <br>the probability of the box to output the currently determined state  |

## Friends

|                | Name           |
| -------------- | -------------- |
| class | **[RoundFunction](Classes/classAbstractBox.md#friend-roundfunction)**  |

## Public Functions Documentation

### function AbstractBox

```cpp
AbstractBox(
    size_t in_size,
    size_t out_size,
    const vector< pair< AbstractBoxPtr, Connection >> & dst_boxes
)
```


**Parameters**: 

  * **in_size** size of the input bits of this box 
  * **out_size** size of the output bits of this box 
  * **dst_boxes** output flow connections to following boxes


**Precondition**: for (auto &dst_box : dst_boxes) { dst_box.first != nullptr && dst_box.second.first.start + dst_box.second.first.len <= out_bits.size() && dst_box.second.first.len == dst_box.second.second.len && dst_box.second.second.start + dst_box.second.second.len <= dst_box.first->[input_size()](Classes/classAbstractBox.md#function-input-size); } 

### function AbstractBox

```cpp
AbstractBox(
    size_t in_size,
    size_t out_size
)
```

similar to the previous constructor, but leaves `dst_boxes` empty 

**Parameters**: 

  * **in_size** size of the input bits of this box 
  * **out_size** size of the output bits of this box


**Precondition**: dst_box != nullptr && out_rng.start + out_rng.len <= out_bits.size() && in_rng.start + in_rng.len <= dst_box->in_bits.size(); 

### function add_dest

```cpp
void add_dest(
    AbstractBoxPtr dst_box,
    BitsRange out_range,
    BitsRange in_range
)
```

add_dest adds a new destination box for the output of the box to flow to 

**Parameters**: 

  * **dst_box** a pointer to the destination box 
  * **out_range** a subrange of `out_bits` from this box that will flow to `dst_box`
  * **in_range** a subrange of `in_bit` from `dst_box` into which the bits will flow 


### function get_input

```cpp
const dynamic_bitset & get_input()
```

getter for `in_bits`

**Return**: `in_bits`

### function get_output

```cpp
const dynamic_bitset & get_output()
```

getter for `out_bits`

**Return**: `out_bits`

### function input_size

```cpp
size_t input_size()
```

getter for the size of `in_bits`

**Return**: `in_bits.size()`

### function output_size

```cpp
size_t output_size()
```

getter for the size of `out_bits`

**Return**: `out_bits.size()`

### function is_determined

```cpp
bool is_determined()
```

getter for `is_det`

**Return**: `is_det`

### function set_input

```cpp
virtual void set_input(
    dynamic_bitset<> bits,
    const BitsRange & rng
)
```

sets a subrange `rng` of the input to the value of `bits`

**Parameters**: 

  * **bits** the bits that will be put in `in_bits`
  * **rng** the subrange in which bits will be put in `in_bits`


**Reimplemented by**: [SBox::set_input](Classes/classSBox.md#function-set-input)


### function notify_all

```cpp
void notify_all()
```

notifies all the destination boxes after the output of the box is determined 

### function determine_next

```cpp
virtual void determine_next() =0
```

method to determine the next best output sorted by probabilities, if all possible outputs have been determined, `is_det` will be set to `true`

**Reimplemented by**: [AbstractBitShiftBox::determine_next](Classes/classAbstractBitShiftBox.md#function-determine-next), [IdentityBox::determine_next](Classes/classIdentityBox.md#function-determine-next), [SBox::determine_next](Classes/classSBox.md#function-determine-next), [XorBox::determine_next](Classes/classXorBox.md#function-determine-next)


### function reset_determination

```cpp
virtual void reset_determination()
```

set the process to be undetermined by setting `is_det` to `false`

**Reimplemented by**: [SBox::reset_determination](Classes/classSBox.md#function-reset-determination)


### function get_probability

```cpp
double get_probability()
```

get the probability of the current characteristic 

**Return**: `prob`

## Protected Attributes Documentation

### variable in_bits

```cpp
dynamic_bitset in_bits;
```

the bits that flow into the box 

### variable out_bits

```cpp
dynamic_bitset out_bits;
```

the bits that flow out of the box 

### variable dst_boxes

```cpp
vector< pair< AbstractBoxPtr, Connection > > dst_boxes;
```

describes how the `out_bits` flow from this box to other following boxes 

### variable is_det

```cpp
bool is_det;
```

a boolean value that should be true if and only if at least one out of all possible outputs has been determined and returned 

### variable prob

```cpp
double prob;
```

the probability of the box to output the currently determined state 

## Friends

### friend RoundFunction

```cpp
friend class RoundFunction(
    RoundFunction 
);
```