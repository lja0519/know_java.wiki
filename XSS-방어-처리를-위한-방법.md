	문제	
		XSS 방어 처리를 위한 escape 함수 버그 
		이미 한번 escape 한  string 을 계속 escape 하면서 unscape 시 문제가 생김
	해결	index 체크로 이미 escape 된 string 은 더이상 escape 하지 않는다.
	구현	이를 구현한 라이브러리를 사용 (lang3 은 deprecated 되었으니 text 패키지 권고)
		
	ex) 	
		input
	TODO1	<
	REAL	<
	TODO2	&lt;
	Bug	&lt;
		
	과정	
	(사내 웹 어플리케이션 취약점 대응 가이드)	
	lang3 의 escapeHtml4 함수에서 제공하는거 외에 추가로 다른 특수문자 처리가 필요	
	->커스터 마이징 하기로 함 ( escapeHtml4 와 비슷하게 구현)	
		
	text 패키지가 정의한 basic 4글자 외에	
		
	BASIC_ESCAPE = {	
	{"\"", "&quot;"}, // " - double-quote	
	{"&", "&amp;"},   // & - ampersand	
	{"<", "&lt;"},    // < - less-than	
	{">", "&gt;"},    // > - greater-than	
	};	
		
	추가로 4글자가 더 필요해서..	
		
	("/",     "&#x2F;"); // / - slash	
	("'",     "&#39;"); // ' - apostrophe	
	("\\(",   "&#40;"); // ( - left parentheses	
	("\\)",   "&#41;"); // ) - right parentheses	
	다음과 같이 구현함	


기존 코드 				
	public static String cleanXSS(String value) {			
				
				
	value = unescape(value);			
				
		//You'll need to remove the spaces from the html entities below		
		value = value.replaceAll("&", "&amp;").replaceAll("\"", "&quot;");		
		value = value.replaceAll("<", "&lt;").replaceAll(">", "&gt;");		
				
		value = value.replaceAll("/", "&#x2F;").replaceAll("'", "&#39;");		
		value = value.replaceAll("\\(", "&#40;").replaceAll("\\)", "&#41;");		
				
		value = value.replaceAll("eval\\((.*)\\)", "");		
		value = value.replaceAll("[\\\"\\\'][\\s]*javascript:(.*)[\\\"\\\']", "\"\"");		
		value = value.replaceAll("script", "");		
				
				
	return value;			
	}			
				
				
	public static String escape(String value) {			
				
		//You'll need to remove the spaces from the html entities below		
		value = value.replaceAll("&#39;", "'");		
		value = value.replaceAll("&#40;", "(").replaceAll("&#41;", ")");		
		value = value.replaceAll("&quot;", "\"").replaceAll("&#x2F;", "/");		
		value = value.replaceAll("&lt;", "<").replaceAll("&gt;", ">");		
		value = value.replaceAll("&amp;", "&");		
		return value;		
	}			


새 코드
새 코드	
	
	private static final Map<CharSequence, CharSequence> KAKAOMAP_ESCAPE;
	static {
	
	
	
	
	
	
	}
	
	private static final Map<CharSequence, CharSequence> KAKAOMAP_UNESCAPE =
	Collections.unmodifiableMap(EntityArrays.invert(KAKAOMAP_ESCAPE));
	
	private static final CharSequenceTranslator ESCAPE_PARAMS;
	static {
	
	
	
	}
	
	private static final CharSequenceTranslator UNESCAPE_PARAMS;
	static {
	
	
	
	}
	
	public static final String escape(final String value) {
	
	
	}
	
	public static final String unescape(final String value) {
	
	}