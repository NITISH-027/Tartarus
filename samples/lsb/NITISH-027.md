I took this photo myself, it is the evening sky near my hostel.



I used pillow in python. The script opens the photo, converts it to RGB, and replaces the last bit of every colour channel with one bit of the flag. The last bit only changes a colour value by 1, so the image looks exactly the same.



I stored the length of the flag in the first 16 bits, so the reader knows how many characters to read back.



To verify, I read all the last bits again in the same order and it printed TARTARUS{sunset\_in\_the\_lowest\_bit}.

