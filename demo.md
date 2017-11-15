
	public void test() throws IOException {
		try(FileInputStream fis=new FileInputStream("amazon_java.html");
				FileOutputStream html=new FileOutputStream("amazon_java_html.html");
				FileOutputStream js=new FileOutputStream("amazon_java_js.html");
						FileOutputStream css=new FileOutputStream("amazon_java_css.html")){
		StreamSperator ss=new StreamSperator(html,js,css);
		int i=-1;
		while((i=fis.read())!=-1) {
			ss.write(i);
		}
		}
	}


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