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

Several searching functions are available:

to be continued