@Test
	public void test() throws IOException {
		try (FileInputStream fis = new FileInputStream("C:\\comp\\amazon_java.html");
				FileOutputStream html = new FileOutputStream("C:\\comp\\amazon_java_html.html");
				FileOutputStream js = new FileOutputStream("C:\\comp\\amazon_java_js.html");
				FileOutputStream css = new FileOutputStream("C:\\comp\\amazon_java_css.html")) {
			StreamSperator ss = new StreamSperator(html, js, css);
			int i = -1;
			while ((i = fis.read()) != -1) {
				ss.write(i);
			}
		}
	}

	@Test
	public void testDeflate3File() throws IOException {
		try (FileInputStream fis = new FileInputStream("C:\\comp\\amazon_java.html");
				DeflaterOutputStream all = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java.deflate"));
				DeflaterOutputStream html = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_html.deflate"));
				DeflaterOutputStream js = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_js.deflate"));
				DeflaterOutputStream css = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_css.deflate"));
				StreamSperator ss = new StreamSperator(html, js, css)) {
			
			int i = -1;
			while ((i = fis.read()) != -1) {
				ss.write(i);
				all.write(i);
				
			}
			
		}
	}
	
	@Test
	public void testDeflateFiltered() throws IOException {
		Deflater[]  defs=new Deflater[4];
		
		for(int i=0;i<4;i++) {
			defs[i]=new Deflater();
//			defs[i].setStrategy(Deflater.);
		}
		
		
		try (FileInputStream fis = new FileInputStream("C:\\comp\\amazon_java.html");
				DeflaterOutputStream all = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java.filtereddeflate"),defs[0]);
				DeflaterOutputStream html = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_html.filtereddeflate"),defs[1]);
				DeflaterOutputStream js = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_js.filtereddeflate"),defs[2]);
				DeflaterOutputStream css = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_css.filtereddeflate"),defs[3]);
				StreamSperator ss = new StreamSperator(html, js, css)) {
			
			int i = -1;
//			byte[]
			while ((i = fis.read()) != -1) {
				ss.write(i);
				all.write(i);
				
			}
			
		}
	}
	
	@Test
	public void testMissingDate() throws IOException {
		FileOutputStream fos=new FileOutputStream("C:\\comp\\amazon_java_copy.html");
		try (FileInputStream fis = new FileInputStream("C:\\comp\\amazon_java.html");
				
				StreamSperator ss = new StreamSperator(fos, fos, fos)) {
			
			int i = -1;
			while ((i = fis.read()) != -1) {
				ss.write(i);
//				all.write(i);
				
			}
			
		}
	}
	
	@Test
	public void testBufferedDeflate() throws IOException {
		Deflater[]  defs=new Deflater[4];
		
		for(int i=0;i<4;i++) {
			defs[i]=new Deflater();
//			defs[i].setStrategy(Deflater.);
		}
		
		int bufferSize=32*1024;
		
		try (FileInputStream fis = new FileInputStream("C:\\comp\\amazon_java.html");
				DeflaterOutputStream all = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java.filtereddeflate"),defs[0],bufferSize);
				DeflaterOutputStream html = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_html.filtereddeflate"),defs[1],bufferSize);
				DeflaterOutputStream js = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_js.filtereddeflate"),defs[2],bufferSize);
				DeflaterOutputStream css = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_css.filtereddeflate"),defs[3],bufferSize);
				StreamSperator ss = new StreamSperator(html, js, css)) {
			
			int i = -1;
//			byte[]
			while ((i = fis.read()) != -1) {
				ss.write(i);
				all.write(i);
				
			}
			
		}
	}
	
	@Test
	public void test2Deflate() throws IOException {
		Deflater[]  defs=new Deflater[4];
		
		for(int i=0;i<4;i++) {
			defs[i]=new Deflater();
//			defs[i].setStrategy(Deflater.);
		}
		
		int bufferSize=32*1024;
		
		try (FileInputStream fis = new FileInputStream("C:\\comp\\amazon_java.html");
				DeflaterOutputStream all = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java.tdeflate"),defs[0],bufferSize);
				DeflaterOutputStream html = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_html.tdeflate"),defs[1],bufferSize);
				DeflaterOutputStream js = new DeflaterOutputStream(
						new FileOutputStream("C:\\comp\\amazon_java_js.tdeflate"),defs[2],bufferSize);
//				DeflaterOutputStream css = new DeflaterOutputStream(
//						new FileOutputStream("C:\\comp\\amazon_java_css.tdeflate"),defs[3],bufferSize);
				StreamSperator ss = new StreamSperator(html, js, html)) {
			
			int i = -1;
//			byte[]
			while ((i = fis.read()) != -1) {
				ss.write(i);
				all.write(i);
				
			}
			
		}
	}