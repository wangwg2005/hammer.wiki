package org.glassfish.grizzly.samples.http2.client;

import java.io.FilterOutputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.nio.ByteBuffer;

public class CssProcessor  extends FilterOutputStream {
	
	
	private static final byte[] SCRIPT = new byte[] { 's', 'c', 'r', 'i', 'p', 't' };
	private static final byte[] STYLE = new byte[] { 's', 't', 'y', 'l', 'e' };
	private static final byte[] COMMENT = new byte[] { '!','-','-' };
	private static final byte[] UNDEFINED_TEXT_TYPE=new byte[] {'t','e','x','t','/','u','n','d','e','f','i','n','e','d'};
	
	private static final char TAG_START = '<';
	private static final char TAG_END = '>';
	private boolean itemStart=false;
	private boolean content=false;
	ByteBuffer buffer=ByteBuffer.allocate(200);

	public CssProcessor(OutputStream out) {
		super(out);
	}
	
	

	@Override
	public void write(int b) throws IOException {
		if(content) {
			if(b=='}') {
				content=false;
			}
			return;
		}
		if(b=='{') {
			if(itemStart) {
				log(buffer.array(),0,buffer.position()+1);
				buffer.rewind();
				itemStart=false;
				content=true;
			}
		}else if(b=='.' || b=='#' ) {
			if(itemStart) {
				log(buffer.array(),0,buffer.position()+1);
				buffer.rewind();
				buffer.put((byte)b);
			}else {
				itemStart=true;
				buffer.put((byte)b);
			}
		}else if(Character.isWhitespace(b) ||b==',') {
			if(itemStart) {
				log(buffer.array(),0,buffer.position()+1);
				buffer.rewind();
				itemStart=false;
			}
		}else if(itemStart){
			buffer.put((byte)b);
		}
	}
	
	
	
	private void log(byte[] out,int offset,int len) {
		System.out.print("-------------------------------");
		System.out.write(out,offset,len);
		System.out.println();
	}

	@Override
	public void write(byte[] b) throws IOException {
		for(byte i:b) {
			write(i);
		}
	}

	@Override
	public void write(byte[] b, int off, int len) throws IOException {
		for(int i=0;i<len;i++) {
			write(b[i+off]);
		}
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
