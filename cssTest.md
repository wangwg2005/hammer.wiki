package http2;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.UnsupportedEncodingException;
import java.util.Calendar;
import java.util.Date;
import java.util.logging.Logger;
import java.util.zip.DeflaterOutputStream;

import org.glassfish.grizzly.samples.http2.client.CssProcessor;
import org.glassfish.grizzly.samples.http2.client.InputStreamFilter;
import org.glassfish.grizzly.samples.http2.client.StreamSperator;
import org.junit.Test;

public class CssTester {
	private static final Logger LOG=Logger.getLogger(CssTester.class.getName());
	

	@Test
	public void test() throws IOException {
				
		final byte[] STYLE="<style".getBytes("UTF-8");
		final byte[] STYLE_END="</style>".getBytes("UTF-8");
		byte[] SCRIPT="text/undefined".getBytes("UTF-8");
		byte[] SCRIPT_END="</script>".getBytes("UTF-8");
		CssProcessor cssp=new CssProcessor(null);

		try (DeflaterOutputStream html = new DeflaterOutputStream( new FileOutputStream("C:\\comp\\amazon_java_nocss.def"));
				DeflaterOutputStream css = new DeflaterOutputStream( new FileOutputStream("C:\\comp\\amazon_java_onlycss.def"));
				InputStreamFilter fis = new InputStreamFilter(new FileInputStream("C:\\comp\\amazon_java.html"))) {
			
			int isCss=-1;
			byte[] start=null;
			byte[] end=null;

			while ((isCss=fis.dumpDate2OutputStream(html, STYLE, SCRIPT))>-1) {
				
				if(isCss==0) {
					start=STYLE;
					end=STYLE_END;
				}else if(isCss==1) {
					start=SCRIPT;
					end=SCRIPT_END;
				}
				LOG.info("entering css");
				html.write(start);
				int style = -1;
				inner:do {
					if((fis.dumpDate2OutputStream(cssp, new byte[] { '{' }, end))!=0 ){
						html.write( end);
						break inner;
					}
					css.write('{');
					style = fis.dumpDate2OutputStream(css, new byte[] { '}' }, end);
					if (style==0) {
						css.write('}');
					}else if(style==1) {
						html.write( end);
					}
				}while (style==0);
			}
		}
	}
	
	@Test
	public void testDic() throws UnsupportedEncodingException {
		byte[] dic="https://images-na.ssl-images-amazon.com/images/".getBytes("UTF-8");
		
	}
	
	@Test
	public void testTime() {
		System.out.println(new Date());
		System.out.println(Calendar.getInstance().getTime());
	}

}
