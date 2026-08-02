

# Miniprogram track

Miniprogram track is a toolkit for mini-program security auditing.

## Disclaimer

This tool is intended solely for security auditing purposes. Users must comply with all applicable laws and regulations when using this tool. Users are responsible for their own actions, and the author assumes no legal liability for any consequences arising from the use of this tool.

## Preview

![example](./docs/assets/images/example.gif)

## Installation

 `npm install @miniprogram-track/cli -g`

## Quick Start

1. Use the `miniprogram-track scan` command to scan the mini-program.
2. Use the `miniprogram-track unpack --pkgPath <pkgPath>` command to unpack the mini-program. After unpacking, a folder named `<appid>` will be generated in the current directory.

## Roadmap

- WeChat Mini Program
  - [x] Windows mini-program scanning
  - [x] Mini-program decompilation
  - [x] Sub-package decompilation
  - [ ] Restore directory structure
  - [ ] Open mini-program debugger on Windows

## References

- [WeChat Mini Program Source Code Reading Notes 1](https://lrdcq.com/me/read.php/66.htm)
- [wxapkg - WeChat Mini Program Decompilation Tool: .wxapkg file scanning, decryption, and unpacking](https://github.com/wux1an/wxapkg)
- [WeChat Mini Program (.wxapkg) Unpacking and "Decompilation" Tool to Restore Pre-compiled Contents](https://bbs.kanxue.com/thread-225289.htm)
- [SS.UnWxapkg](https://github.com/chenrensong/SS.UnWxapkg)
- [Step-by-Step Guide: Full Process of WeChat Mini Program Packet Capture, Decryption, and Decompilation Tool Usage (Highly Detailed)](https://juejin.cn/post/7312678013559636006)
- [[Web Practice] Zero-Basis WeChat Mini Program Reverse Engineering](https://forum.butian.net/share/2570)
- [Windows PC wxpkg File Decryption (Non-Unpacking)](https://github.com/BlackTrace/pc_wxapkg_decrypt)
- [Practical WeChat Reverse Engineering Tutorial](https://www.youtube.com/playlist?list=PLwIrqQCQ5pQmA0OBlMtRCx1FLa3KMQXIJ)
- [PcWeChatHooK](https://github.com/zmrbak/PcWeChatHooK)
- [WeChat-Hook](https://github.com/aixed/WeChat-Hook)
- [RevokeMsgPatcher](https://github.com/huiyadanli/RevokeMsgPatcher)
- [unveilr-v2.0.0](https://github.com/junxiaqiao/unveilr-v2.0.0)

## License

MIT © AEPKILL
