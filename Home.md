---
title: Classes

---

# Classes




* **class [AbstractBitShiftBox](Classes/classAbstractBitShiftBox.md)** <br>An [AbstractBitShiftBox]() represents a generic box that transforms input in output by shifting bits around. 
* **class [AbstractBox](Classes/classAbstractBox.md)** <br>An [AbstractBox]() represents an abstract idea of a block cipher component such as a Pbox, Sbox, Xor, Addition, etc. A cipher is composed of multiple such `boxes` that communicate with each other through connections. 
* **struct [BitsRange](Classes/structBitsRange.md)** <br>[BitsRange]() represents a way to represent a subrange of bits of a box. 
* **class [CipherAnalyzer](Classes/classCipherAnalyzer.md)** 
* **class [EBox](Classes/classEBox.md)** <br>An [EBox]() is a box that takes the input bits and expands them to the output by using some of multiple times. 
* **class [IdentityBox](Classes/classIdentityBox.md)** <br>An [IdentityBox]() is a box that represents the identity function `out_bits[i] = in_bits[i]`. An [IdentityBox]() is useful as an accumulator for bits from multiple previous boxes which will then be sent to multiple following boxes. 
* **class [PBox](Classes/classPBox.md)** <br>A [PBox]() is a box that takes the input bits and permutes them to get the output. 
* **class [RoundFunction](Classes/classRoundFunction.md)** <br>The [RoundFunction]() class. 
* **class [SBox](Classes/classSBox.md)** <br>An [SBox]() is a box that applies an arbitrary substitution on the input based on a substitution table. Since the actual value of the difference between pairs of inputs will change depending on the key bytes, this is a non-deterministic element in the cipher. 
* **class [XorBox](Classes/classXorBox.md)** <br>A [XorBox]() is a box that computes the bitwise xor of two inputs. In order to simplify the implementation the the [XorBox]() takes only one input `in_bits` but of size double of that of `out_bits`. the first half of `in_bits` represents the first of the two inputs, and the second half represents the last of the two inputs. 
* **namespace [boost](Namespaces/namespaceboost.md)** 
* **namespace [std](Namespaces/namespacestd.md)** 



-------------------------------

Updated on 2023-05-06 at 17:51:25 +0100