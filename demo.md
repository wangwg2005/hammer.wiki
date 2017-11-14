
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