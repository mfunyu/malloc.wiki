# Structure explanations

## Things to keep in mind

- Fragmentation
  - Even if there is enough unused memory in total, the blocks could be divided into small pieces not allowing a large allocation

- Space-efficiency
  - Adding extra metadata such as header and footer for each allocation will reduce the space efficiency

## Zone
By dividing zones, the 
The ideal implementation is to identify the zone from the block itself. However, adding metadata will increase the header size for each block and increase overhead.

![ft_malloc](https://github.com/mfunyu/malloc/assets/60470877/40ea80fb-2e8a-4f91-a58b-7f26cf748f11)

> OSX uses the address of the block to check if it belongs to a zone.
> It uses a hash table to avoid looping through all the regions in each zone.
> ex) [`hash_lookup_region_no_lock`](https://opensource.apple.com/source/Libc/Libc-594.1.4/gen/magazine_malloc.c.auto.html#:~:text=static%20INLINE%20region_t-,tiny_region_for_ptr_no_lock(szone_t%20*szone%2C%20const%20void%20*ptr),-%7B%0A%20%20%20%20rgnhdl_t%20r%20%3D%20hash_lookup_region_no_lock)

## Manage unused blocks
To allow O(1) access to an unused block, create a free list 
- store all freed blocks in a single list
- empty until `free` is called for the first time