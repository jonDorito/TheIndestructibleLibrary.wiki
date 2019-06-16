## Huffman Coding

The algorithm is divided in a compression and decompression method.
Since this Huffman is implemented to work on the storage of the database, and this last is manipulated in the server as a mere string, the algorithm is implemented to compress a string.

## Huffman Compression

In the compression method a string is received for processing, the first step executed is to create a unordered map with pairs type characters and integers, then the string is traversed counting and registering the times each character appears.

Once the counting is finished, a basic structure Node is used, this struct has the following members: a char variable, a integer frequency, and left/right pointers to other Nodes.

A priority queue is created, and for each char/frequency pair a node is created and pushed into it, with the left/right pointers as null.

Next, the idea is to build a tree out of the queue, so while the size of the queue is not one (the root) the nodes with the lowest frequency are set as the left and right pointers of a new node that has his frequency as the sum of both, and this new node is push to the queue.

When the queue gets out of the while loop, it means that a root has being created and all nodes are nested in a way into others.

Since the next step is to generate and register the Huffman codes, a linked list of Key Value class is created, this implemented class stores a key and a value as strings. So to fill the codes in this linked lists recursivity is used to traversed the three from its root until a dead end, a null left or right pointer, is found, under this condition the characters hold is registered as a key and the code generated concatenating zeros and ones is inserted as the value, and then both added to the list as a new register.

Once the codes are possessed, the input string is traversed once more and for each character, his respective Huffman code is concatenated to have as a result the string compressed in zeros and ones.

## Huffman Decompression

For the decompression, having the compressed string and the KeyValue list mentioned above, the string's very first cero/one is stored and looked up if it matches to any value in the KeyValue list. If a match is found, his respective key is concatenated for the result and the part of the string is cut from the original, if not, the amout of zero/ones is increased by one and the above procedure of looking for matches is repeated. This if/else process is loop until the compressed string is empty, hence, the original string is fully concatenated and restored.


***

## Rebuild Lost Disk

For rebuilding the a lost disk on our the RAID 5 the first thing that is need is to know which disk failed. For doing this the RAID manager checks which disk cannot be aopened, after knowing wich disk cannot be accessed the manager creates it. Now we have to know how many files were on the disk at the time it failed and which files were. For doing the first the manager already has a counter for the amount of images stored on the RAID, and because there is only a singe image file per disk the amount of images stored on the disk is the same as the amount of files on each disk, therefore the amount of files lost. Then we have to know which part was lost from each image, for doing this we simply check  if the parity of the image was stored on the failed disk. We do this beacuse on each disk there can be either the part from that disk, for example the image MOON could have stored on the disk E eaither MOONe or MOONp, from parity, and if it were the disk B it could have MOONb or MOONp. When we know if the parity was outside of the lost disk or inside we simple created the lost file by using the same method we previously used for calculating the parity. And know the lost disk is rebuilt.