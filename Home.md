package org.glassfish.grizzly.samples.http2.client;

import java.io.FilterInputStream;
import java.io.FilterOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.ByteBuffer;
import java.util.Arrays;

public class StreamSperator extends FilterOutputStream {

	private OutputStream os1;
	private OutputStream os2;
	private OutputStream os3;

	private OutputStream currentOs;

	public StreamSperator(OutputStream os1, OutputStream os2, OutputStream os3) {
		super(os1);
		this.os1 = os1;
		this.os2 = os2;
		this.os3 = os3;
	}

	private static final String[] tags = new String[] { "script", "style" };
	private static final byte[] SCRIPT = new byte[] { 's', 'c', 'r', 'i', 'p', 't' };
	private static final byte[] STYLE = new byte[] { 's', 't', 'y', 'l', 'e' };

	private static final char TAG_START = '<';
	private static final char TAG_END = '>';

	public static void main(String[] args) {

	}

	public void init() {

	}

	private byte[] buffer = new byte[100];
	private int preChar;
	private int len;

	private int io = 0;

	private enum Status {
		TAG_NAME, CONTENT;
	}

	private Status status = Status.CONTENT;
	private int tagPosition = 0;

	@Override
	public void write(int b) throws IOException {
		switch (b) {
		case TAG_START:
			status = Status.TAG_NAME;
			tagPosition=0;
			break;
		case TAG_END:
			// end element
			// if(buffer[tagPosition-1]=='/') {
			//
			// }s
			processTag();
			status = Status.CONTENT;
			break;
		default:
			if (status == Status.TAG_NAME) {
				buffer[tagPosition++] = (byte) b;
			}else {
				currentOs.write(b);
			}

		}

	}

	private void processTag() throws IOException {

		int result = compareTagName(buffer);

		if (result == 0) {
		
		}else if( buffer[tagPosition - 1] == '/') {
			changeIO(os1);
		}else if(result==1) {
			changeIO(os2);
		}else if(result==2) {
			changeIO(os3);
		}
		
		currentOs.write(TAG_START);
		currentOs.write(TAG_START);
		currentOs.write(TAG_END);

	}

	private void changeIO(OutputStream os) {
		currentOs=os;

	}

	private int compareTagName(byte[] buffer2) {
		if (compareByteArrey(SCRIPT, buffer2)) {
			return 1;
		} else if (compareByteArrey(STYLE, buffer2)) {
			return 2;
		} else {
			return 0;
		}

	}

	private boolean compareByteArrey(byte[] arr1, byte[] arr2) {
		int len = arr1.length;
		for (int i = 0; i < len; i++) {
			if (arr1[i] != arr2[i])
				return false;
		}
		return true;

	}

	@Override
	public void write(byte[] b) throws IOException {
		super.write(b);
	}

	@Override
	public void write(byte[] b, int off, int len) throws IOException {
		super.write(b, off, len);
	}

	@Override
	public void flush() throws IOException {
		super.flush();
	}

	@Override
	public void close() throws IOException {
		super.close();
	}

}
