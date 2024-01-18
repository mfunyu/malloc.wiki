# Structure explanations

## Things to keep in mind

- Fragmentation
  - Even if there is enough unused memory in total, the blocks could be divided into small pieces not allowing a large allocation

- Space-efficiency
  - Adding extra metadata such as header and footer for each allocation will reduce the space efficiency

# Basic structure
<img src="https://github.com/mfunyu/malloc/assets/60470877/40ea80fb-2e8a-4f91-a58b-7f26cf748f11" alt="ft_malloc" width="50%" height="auto">

#### zone
- zone: All allocations are categorized into 3 zones by their size. Tiny, Small, and Large.
#### Tiny and Small
- magazine: Each zone has a magazine that contains metadata for each zone.
- region: Each magazine has one region at initialization and it allocates new regions as needed. 
#### Large
- allocations(list): Keeps track of all large allocations.

> [Compare with OSX]
> - OSX malloc has a rack for each zone
> - In a rack, there are multiple magazines: one magazine per physical core.
> - more details: [The macOS/iOS default heap](https://www.synacktiv.com/ressources/Sthack_2018_Heapple_Pie.pdf#page=15)

## Zones
By dividing zones, the 

The ideal implementation is to identify the zone from the block itself.


> [Compare with OSX]
> - OSX malloc uses the address of the block to check if it is in a range of a region that belongs to a zone.
> - It uses a hash table to avoid looping through all the regions in each zone.
> - ex) [`hash_lookup_region_no_lock`](https://opensource.apple.com/source/Libc/Libc-594.1.4/gen/magazine_malloc.c.auto.html#:~:text=static%20INLINE%20region_t-,tiny_region_for_ptr_no_lock(szone_t%20*szone%2C%20const%20void%20*ptr),-%7B%0A%20%20%20%20rgnhdl_t%20r%20%3D%20hash_lookup_region_no_lock)

## Freelist (Manage unused blocks)
To allow O(1) access to an unused block, create a free list 

- empty until `free` is called for the first time
- after each free, store the freed block in a list
- tiny zone and small zone each has a single freelist.
