package org.glassfish.grizzly.samples.http2.client;

import java.io.FilterInputStream;
import java.io.FilterOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.ByteBuffer;
import java.util.Arrays;
import java.util.logging.Logger;

public class StreamSperator extends FilterOutputStream {
	
	private static final Logger LOG=Logger.getLogger(StreamSperator.class.getName());

	private OutputStream html;
	private OutputStream js;
	private OutputStream style;

	private OutputStream currentOs;
	
	private int counter;
	
	

//	private static final String[] tags = new String[] { "script", "style" };
	private static final byte[] SCRIPT = new byte[] { 's', 'c', 'r', 'i', 'p', 't' };
	private static final byte[] STYLE = new byte[] { 's', 't', 'y', 'l', 'e' };
	private static final byte[] COMMENT = new byte[] { '!','-','-' };
	private static final byte[] UNDEFINED_TEXT_TYPE=new byte[] {'t','e','x','t','/','u','n','d','e','f','i','n','e','d'};
	
	private static final char TAG_START = '<';
	private static final char TAG_END = '>';


	private byte[] buffer = new byte[201];
//	private int preChar;
//	private int len;
//
//	private int io = 0;

	private enum Status {
		TAG_NAME, CONTENT;
	}

	private Status status = Status.CONTENT;
	private int tagPosition = 0;
	private int thredhold=200;
	
	private boolean defaultingIO=false;
	private OutputStream previousOs;
	private boolean cssStyle=false;
	
	public StreamSperator(OutputStream html, OutputStream js, OutputStream css) {
		super(html);
		this.html = html;
		this.js = js;
		this.style = css;
		currentOs=html;
		previousOs=html;
	}

	@Override
	public void write(int b) throws IOException {
		
		switch (b) {
		case TAG_START:
			if(status==Status.TAG_NAME) {
				previousOs.write(TAG_START);
				previousOs.write(buffer,0,tagPosition);
			}
			status = Status.TAG_NAME;
			tagPosition=0;
			break;
		case TAG_END:
			// end element
			// if(buffer[tagPosition-1]=='/') {
			//
			// }s
			if(status != Status.TAG_NAME) {
				currentOs.write(b);
			}else {
				processTag();
				status = Status.CONTENT;
			}
			break;
		default:
			
			if (status == Status.TAG_NAME) {
				buffer[tagPosition++] = (byte) b;
				if(tagPosition>thredhold) {
//					System.out.write(buffer, 0, tagPosition);
					currentOs.write(TAG_START);
					currentOs.write(buffer,0,tagPosition);
					status = Status.CONTENT;
				}
			}else if(defaultingIO &&Character.isWhitespace(b)) {
				previousOs.write(b);
				return;
			}else{
				defaultingIO=false;
				currentOs.write(b);
			}

		}

	}

	private void processTag() throws IOException {
		

		int result = compareTagName(buffer);

		if(result==0) {
			if(defaultingIO) {
				defaultingIO=false;
			}
			writeBuffer();
		}else if (result == 4) {
			writeBuffer();
		}else if( buffer[tagPosition - 1] == '/'|| buffer[0]=='/') {
			writeBuffer();
			changeIO(html);
			
		}else if(result==1) {			
			changeIO(js);
			writeBuffer();
		}else if(result==2) {
			changeIO(style);
			writeBuffer();
		}else if(result==3) {
			changeIO(style);
			writeBuffer();
			buffer[37]=0;
		}
		
	}
	
	private void writeBuffer() throws IOException {
		if(defaultingIO) {
			previousOs.write(TAG_START);
			previousOs.write(buffer,0,tagPosition);
			previousOs.write(TAG_END);
		}else {
			currentOs.write(TAG_START);
			currentOs.write(buffer,0,tagPosition);
			currentOs.write(TAG_END);
		}
	}
		

	private void changeIO(OutputStream os) throws IOException {
		if(currentOs==os) {
			LOG.info("changing to current os . skip this operation");
			return;
		}
		
		if(defaultingIO) {
			if(previousOs==os) {
				LOG.info("revert io,"+ --counter);
//				previousOs.write('-');
//				currentOs.write('-');
				currentOs=previousOs;
				
			}else {
				LOG.info("changing output stream1:"+ ++counter);
//				currentOs.flush();
				previousOs=currentOs;
				currentOs=os;
				
//				previousOs.write(']');
//				currentOs.write('[');
			}
			defaultingIO=false;
		}else {
			LOG.info("changing output stream2:"+ ++counter);
//			currentOs.flush();
			previousOs=currentOs;
			currentOs=os;
			defaultingIO=os==html;
//			previousOs.write(']');
//			currentOs.write('[');
		}
		
		
		
		
		
	}

	private int compareTagName(byte[] buffer2) {
		int offset=0;
		if(buffer2[0]=='/') {
			offset=1;
		}
		if (compareByteArray(SCRIPT, buffer2,offset)) {
			if(compareByteArray(UNDEFINED_TEXT_TYPE,buffer2,37)) {
				return 3;
			}
			return 1;
		} else if (compareByteArray(STYLE, buffer2,offset)) {
			return 2;
		} else if(compareByteArray(COMMENT, buffer2,offset)){
			return 4;
		}else{
			return 0;
		}

	}
	
	/**
	 * 
	 * @param arr1
	 * @param arr2
	 * @param offset offset for the 2nd array
	 * @return
	 */
	private boolean compareByteArray(byte[] arr1, byte[] arr2,int offset) {
		int len = arr1.length;
		int b=offset;
		for (int i = 0; i < len; i++) {
			
			if (arr1[i] != arr2[b++])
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
