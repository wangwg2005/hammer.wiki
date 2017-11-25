package org.glassfish.grizzly.samples.http2.client;

import java.io.FilterInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;

public class InputStreamFilter extends FilterInputStream {
	
	private byte[] buffer=new byte[200];

	public InputStreamFilter(InputStream in) {
		super(in);
	}

	/**
	 * 
	 * @param os
	 * @param expectedSeperator
	 * @throws IOException
	 */
	public int dumpDate2OutputStream(OutputStream os, byte[] expectedSeperator, byte[] end) throws IOException {
		if (os == null || expectedSeperator == null || expectedSeperator.length == 0) {
			throw new IllegalArgumentException();
		}
		int i = -1;
		outer: while ((i = this.read()) != -1) {
			if (i == expectedSeperator[0]) {
				int j = 0;
				int len = expectedSeperator.length;
				while (++j < len && (i = read()) != -1) {
					if (i != expectedSeperator[j]) {
						os.write(expectedSeperator, 0, j );
						os.write(i);
						continue outer;
					}
				}
				if (j != len) {
					os.write(expectedSeperator, 0, j - 1);
				}
				
				return j==len?0:-1;

			} else if (end !=null &&i == end[0]) {
				int j = 0;
				int len = end.length;
				while (++j < len && (i = read()) != -1) {
					if (i != end[j]) {
						os.write(end, 0, j );
						os.write(i);
						continue outer;
					}
				}
				if (j != len) {
					os.write(end, 0, j - 1);
				}
				 return j==len?1:-1;
			} else {
				os.write(i);
			}
		}
		return -1;
	}
	
	
	/**
	 *
	 * the bufferr is 200 byte;
	 * @param expectedSeperator
	 * @param end
	 * @return
	 * @throws IOException 
	 */
//	public String dumpDate2String( byte[] expectedSeperator, byte[] end) {
//		int bufLen =0;
//		if ( expectedSeperator == null || expectedSeperator.length == 0) {
//			throw new IllegalArgumentException();
//		}
//		int i = -1;
//		outer: while ((i = this.read()) != -1) {
//			if (i == expectedSeperator[0]) {
//				int j = 0;
//				int len = expectedSeperator.length;
//				while (++j < len && (i = read()) != -1) {
//					if (i != expectedSeperator[j]) {
//						System.arraycopy(expectedSeperator, 0, buffer, bufLen, j);
//						bufLen+=j;
//						continue outer;
//					}
//				}
//				if (j != len) {
//					os.write(expectedSeperator, 0, j - 1);
//				}
//				
//				return j==len?0:-1;
//
//			} else if (end !=null &&i == end[0]) {
//				int j = 0;
//				int len = end.length;
//				while (++j < len && (i = read()) != -1) {
//					if (i != end[j]) {
//						os.write(end, 0, j );
//						os.write(i);
//						continue outer;
//					}
//				}
//				if (j != len) {
//					os.write(end, 0, j - 1);
//				}
//				 return j==len?1:-1;
//			} else {
//				os.write(i);
//			}
//		}
//		return null;
//	}
	
	public String dumpDate2String( ) throws IOException {
		int len =0;
		
		int i = -1;
		while ((i = this.read()) != -1) {
			if(i=='{') {
				return new String(buffer,0,len);
			}else {
				buffer[len++]=(byte)i;
			}
		}
		return null;
	}

}
