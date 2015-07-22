Welcome to the simple_bitmap wiki!

This page will illustrate the uses of the functions provided in simple_bitmap.

The functions are introduced in same order in header file, and is intended to be read alongside with the header file.

simple_bitmap itself does not handle memory management, so the "raw" map needs to be allocated by the programmer. The length of the raw map can be determined using get_bitmap_map_block_number(size_in_bits) macro as demonstrated below.

    map_block raw_map[get_bitmap_map_block_number(1000)]; // we want to have 1000 bits

The raw map can then be used to initialise a simple_bitmap, with

    bitmap_init(pointer_to_bitmap, start_of_raw_map, end_of_raw_map, size_in_bits, default_bit_value)

where either end_of_raw_map or size_in_bits must be provided to determine the length
default_bit_value specifies the initial values to take, anything greater than 1 will cause the function to leave the raw map as it is

    simple_bitmap bitmap;
    bitmap_init(&bitmap, raw_map, NULL, 1000, 0);  // normal use, initialising the 1000 bits to 0

You may also overwrite the entire bitmap with 0s or 1s without reinitialising the bitmap with

    bitmap_zero(pointer_to_bitmap);
    bitmap_one(pointer_to_bitmap);

Normal reading/writing can be done by:

    bitmap_read(pointer_to_bitmap, index, pointer_to_result);
    bitmap_write(pointer_to_bitmap, index, input_value);

Several searching functions will be illustrated below.

    bitmap_first_one_bit_index(pointer_to_bitmap, pointer_to_result, bit_to_skip_to);
    bitmap_first_zero_bit_index(pointer_to_bitmap, pointer_to_result, bit_to_skip_to);

The two functions return the index of the first 0 or 1 they find in the bitmap, starting on the bit_to_skip_to.
They will return SEARCH_FAIL (see simple_something_error.h) when the target cannot be found, and the result will be set to larger than the length of map.

Example:

    map_block ret;
    bitmap_first_one_bit_index(&bitmap, &ret, 0);    // search first 1 from beginning
    bitmap_first_zero_bit_index(&bitmap, &ret, 10);  // search first 0 from 10th bit

The other two functions look for a chunk of 0s or 1s instead of just one bit.

    bitmap_first_one_cont_group(pointer_to_bitmap, pointer_to_result_cont_group, bit_to_skip_to);
    bitmap_first_zero_cont_group(pointer_to_bitmap, pointer_to_result_cont_group, bit_to_skip_to);

Cont(tinuous) group specifies the type of the bit (0 or 1), the start (index of first bit), and the length of the group. (see header file)

Example:

    bitmap_cont_group ret_grp;
    bitmap_first_one_cont_group(&bitmap, &ret_grp, 0);   // first continuous group of 1s from beginning
    bitmap_first_zero_cont_group(&bitmap, &ret_grp, 10); // first continuous group of 0s from 10th bit

Update the number of 0s and 1s in a bitmap, and trim away the bits outside of the bitmap.

    bitmap_count_zeros_and_ones(pointer_to_bitmap);

This updates the meta data of the bitmap, and should be called when the raw map is modified directly via means outside of bitmap_write.

Example:

    raw_map[0] = 0xFC;
    bitmap_count_zeros_and_ones(&bitmap);   // ensure the bitmap reflects the actual situation, important for correctness

Copy one bitmap to another

    bitmap_copy(pointer_to_source_bitmap, pointer_to_destination_bitmap, allow_truncation, default_value);

If the source bitmap is shorter than or equal to the destination bitmap, then the content will be copied and the unused space will be initialised according to the default_value(again, if >1, leave it as it is).

If the source bitmap is longer than the destination bitmap, then the function will check if truncation is allowed. If truncation is not allowed, the function returns GENERAL_FAIL. If truncation is allowed, the portion possible for copying will be copied from source to destination.

bitmap_copy updates the metadata with bitmap_count_zeros_and_ones after copying.

Copy metadata

    bitmap_meta_copy(pointer_to_source_bitmap, pointer_to_destination_bitmap);

Mainly useful for backup of bitmaps as it only copies the metadata directly without any other operations.

Growing/shrinking of bitmap

Note that the functions below do not handle the related memory management one may need.

    bitmap_grow(pointer_to_bitmap, new_end_of_raw_map, new_length, default_value);
    bitmap_shrink(pointer_to_bitmap, new_end_of_raw_map, new_length);

bitmap_grow ensures the new_length must be strictly larger than the original length, bitmap_shrink ensures the new_length must be strictly smaller than the origianl length. Both functions will return WRONG_INPUT if the new_length cannot be processed.

The new space obtained via growth will be initialised according to default_value(same rules as mentioned before).

Both functions update the counts via bitmap_count_zeros_and_ones at the end.

Display functions:

    bitmap_show(pointer_to_bitmap);
    bitmap_cont_group_show(pointer_to_cont_group);
    bitmap_raw_show(pointer_to_bitmap);

The three functions provide very basic output of the information of bitmap metadata, cont group data and content of raw map, respectively.