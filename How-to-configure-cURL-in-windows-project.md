## https://curl.haxx.se/download.html
### Extract & access winbuild/ folder with Prompt:
cmd -> x86 Native Tools Command Prompt for VS 2017 -> [ENTER]

```
set RTLIBCFG=static
nmake /f Makefile.vc mode=static vc=15 debug=no // if you use Debug env
nmake /f Makefile.vc mode=static vc=15 debug=no // if you use Release env
```
### Move files to project & use them
```c++
#define CURL_STATICLIB
#include "Release/include/curl/curl.h"
#pragma comment (lib,"Release/lib/libcurl_a.lib")
```
### Use project settings for Additional Dependencies from here
https://github.com/theworlddecoded/cplusplus/wiki/Configure-Visual-C-apps-to-work-on-Windows-XP

### Example function:
```c++
void get_content_from_web()
{
	curl_global_init(CURL_GLOBAL_ALL);
	CURL *curl = nullptr;
	curl = curl_easy_init();

	if (curl)
	{
		curl_easy_setopt(curl, CURLOPT_URL, "http://www.dns.com/_file_with_content.html");
		curl_easy_setopt(curl, CURLOPT_WRITEDATA, &here_is_the_value);
		curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, writer);
		CURLcode code = curl_easy_perform(curl);
		curl_easy_cleanup(curl);
	}

	curl_global_cleanup();
}

static int writer(char *data, size_t size, size_t nmemb, string *writerData)
{
	if (writerData == NULL)
		return 0;
	writerData->append(data, size*nmemb);
	return size * nmemb;
}
```

