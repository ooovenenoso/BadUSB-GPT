# BadUSB-GPT

`PentestGPT.txt` is the only script in this repository. It uses OpenAI GPT to produce a defensive assessment report from a Windows inventory. OpenAI is the only supported provider.

**Sole maintainer:** `ooovenenoso`

## Authorization and privacy

Use only in an isolated lab on systems you own or have explicit written permission to assess. Permission to assess a device does not automatically include permission to share its data with OpenAI.

The inventory sent to OpenAI can include the computer name, operating system details, last boot time, recent update identifiers, network adapter descriptions, firewall profiles, local usernames and process names. Do not proceed if your data policy prohibits this disclosure.

The public file contains an API key placeholder. Never commit or share credentials, private copies containing keys, or reports with identifiable system data. Treat model recommendations as guidance for human review, not verified findings.

## Supporters and donations

If this project helps you, caffeine is appreciated: [Buy Me a Coffee](https://www.buymeacoffee.com/ooovenenoso).

## License

```text
MIT License

Copyright (c) 2023 ooovenenoso

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
