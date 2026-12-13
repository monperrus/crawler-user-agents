# crawler-user-agents

This repository contains a list of of HTTP user-agents used by robots, crawlers, and spiders as in single JSON file.

* NPM package: <https://www.npmjs.com/package/crawler-user-agents>
* Go package: <https://pkg.go.dev/github.com/monperrus/crawler-user-agents>
* PyPi package: <https://pypi.org/project/crawler-user-agents/>

Each `pattern` is a regular expression. It should work out-of-the-box wih your favorite regex library.

## Sponsor

💼 **Using crawler-user-agents in a commercial product?** This package is free to use, but it takes real time to maintain and expand. If it's providing value (and it probably is), please consider [sponsoring at the commercial tier](https://github.com/sponsors/monperrus?frequency=recurring).

It keeps the project alive and actively maintained. Your company can afford it. 🙏

## Install

### Direct download

Download the [`crawler-user-agents.json` file](https://raw.githubusercontent.com/monperrus/crawler-user-agents/master/crawler-user-agents.json) from this repository directly.

### Javascript

crawler-user-agents is deployed on npmjs.com: <https://www.npmjs.com/package/crawler-user-agents>

To use it using npm or yarn:

```sh
npm install --save crawler-user-agents
# OR
yarn add crawler-user-agents
```

In Node.js, you can `require` the package to get an array of crawler user agents.

```js
const crawlers = require('crawler-user-agents');
console.log(crawlers);
```

### Python

Install with `pip install crawler-user-agents`

Then:

```python
import crawleruseragents
if crawleruseragents.is_crawler("Googlebot/"):
   # do something
```

or:

```python
import crawleruseragents
indices = crawleruseragents.matching_crawlers("bingbot/2.0")
print("crawlers' indices:", indices)
print(
    "crawler's URL:",
    crawleruseragents.CRAWLER_USER_AGENTS_DATA[indices[0]]["url"]
)
```

Note that `matching_crawlers` is much slower than `is_crawler`, if the given User-Agent does indeed match any crawlers.

### Go

Go: use [this package](https://pkg.go.dev/github.com/monperrus/crawler-user-agents),
  it provides global variable `Crawlers` (it is synchronized with `crawler-user-agents.json`),
  functions `IsCrawler` and `MatchingCrawlers`.

Example of Go program:

```go
package main

import (
	"fmt"

	"github.com/monperrus/crawler-user-agents"
)

func main() {
	userAgent := "Mozilla/5.0 (compatible; Discordbot/2.0; +https://discordapp.com)"

	isCrawler := agents.IsCrawler(userAgent)
	fmt.Println("isCrawler:", isCrawler)

	indices := agents.MatchingCrawlers(userAgent)
	fmt.Println("crawlers' indices:", indices)
	fmt.Println("crawler's URL:", agents.Crawlers[indices[0]].URL)
}
```

Output:

```
isCrawler: true
crawlers' indices: [237]
crawler' URL: https://discordapp.com
```

## Web Bot Auth

Some records include optional `verification` metadata for [Web Bot Auth](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/), which uses HTTP Message Signatures ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html)):

```json
"verification": [{
  "type": "web-bot-auth",
  "directory": "https://agent.bot.goog/.well-known/http-message-signatures-directory"
}]
```

`directory` is the canonical HTTPS URL of the operator's JSON Web Key Set. Consumers can match the URL from a request's `Signature-Agent` header, resolve keys, and verify its `Signature`/`Signature-Input` using an RFC 9421 implementation such as [Cloudflare's Web Bot Auth libraries](https://github.com/cloudflare/web-bot-auth). Key rotation is handled by fetching the directory, not by copying keys into this package.

**A User-Agent match or a directory URL is not authentication.** Only a successfully verified request signature authenticates the signing identity; signatures do not imply authorization or that the User-Agent itself was signed. Some requests may remain unsigned, and hosted browser identities may be shared by many customers.

## Contributing

I do welcome additions contributed as pull requests.

The pull requests should:

* contain a single addition
* specify a discriminant relevant syntactic fragment (for example "totobot" and not "Mozilla/5 totobot v20131212.alpha1")
* contain the pattern (generic regular expression), the discovery date (year/month/day) and the official url of the robot
* result in a valid JSON file (don't forget the comma between items)
* insert the entry at its alphabetical place: entries are sorted case-insensitively by pattern, which CI checks (`node format.js --generate` sorts and formats the file)

Example:

    {
      "pattern": "rogerbot",
      "addition_date": "2014/02/28",
      "url": "http://moz.com/help/pro/what-is-rogerbot-",
      "instances" : ["rogerbot/2.3 example UA"],
      "tags": ["seo"]
    }

## License

The list is under a [MIT License](https://opensource.org/licenses/MIT). The versions prior to Nov 7, 2016 were under a [CC-SA](http://creativecommons.org/licenses/by-sa/3.0/) license.

## Related work

There are a few wrapper libraries that use this data to detect bots:

 * [Voight-Kampff](https://github.com/biola/Voight-Kampff) (Ruby)
 * [isbot](https://github.com/Hentioe/isbot) (Ruby)
 * [crawlers](https://github.com/Olical/crawlers) (Clojure)
 * [isBot](https://github.com/omrilotan/isbot) (Node.JS)
 * [crawler-user-agents](https://github.com/ap-1/crawler-user-agents) (Rust)

Other systems for spotting robots, crawlers, and spiders that you may want to consider are:

 * [Crawler-Detect](https://github.com/JayBizzle/Crawler-Detect) (PHP)
 * [BrowserDetector](https://github.com/mimmi20/BrowserDetector) (PHP)
 * [browscap](https://github.com/browscap/browscap) (JSON files)
