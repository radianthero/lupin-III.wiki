NewGBAXL made a handy script that takes all the tpl and extracts them. Simply run this as a .bat, or in cmd. An example is shown at the bottom.

    `import struct

    import struct

    def extract_tpls(input_file, output_folder):
    with open(input_file, 'rb') as file:
        file_content = file.read()

        # Initialize variables for offset and start index
        offset = file_content.find(b'\x00\x20\xAF\x30')
        count = 0

        while offset != -1:
            # Find the next occurrence of the offset
            next_offset = file_content.find(b'\x00\x20\xAF\x30', offset + 4)

            # Calculate the size of the TPL data
            tpl_size = next_offset - offset if next_offset != -1 else len(file_content) - offset

            # Extract TPL data
            tpl_data = file_content[offset:offset + tpl_size]

            # Save TPL to the output folder using hex value for offset and index
            with open(f'{output_folder}/tpl_{count}_{hex(offset)[2:]}.tpl', 'wb') as tpl_file:
                tpl_file.write(tpl_data)

            # Update offset for the next iteration
            if next_offset != -1:
                offset = next_offset
            else:
                break

            count += 1

# Example usage
extract_tpls(r'C:\Users\newgb\Downloads\lupin1out\root\z\gfil.BIN', r'C:\Users\newgb\Downloads\lupin1out\root\z\out')`
