<table border="0">
  <tr>
    <td>
      <!-- VERSION -->v6.05.25<br>
      <!-- DATE -->24-May-2026<br>
      macOS<br>
      <a href="https://landenlabs.com">Home</a>
    </td>
    <td>
      <a href="https://landenlabs.com">
        <img src="screens/landen_labs_300.webp" width="300" alt="LanDen Labs">
      </a>
    </td>
  </tr>
</table>

# llblend
OSX / Linux / DOS Experiment

[![Build status](https://github.com/landenlabs/llblend/actions/workflows/build.yml/badge.svg)](https://github.com/landenlabs/llblend/actions/workflows/build.yml)

### Dependencies
* [FreeImage](https://freeimage.sourceforge.io/) - image loading/decoding library (header bundled at `llblend/freeimage/FreeImage.h`; library must be available at link time)

### TODO add notes here

<pre>
</pre>

Visit home website

[https://landenlabs.com](https://landenlabs.com)


Help Banner:
<pre>
llblend  Dennis Lang <!-- VERSION -->v6.05.25<!-- DATE -->24-May-2026 (landenlabs.com)

Des: 'Patented Image Blend
Use: llblend [options] directories...   or  files

 Options (only first unique characters required, options can be repeated):

   -includefile=&lt;filePattern&gt;
   -excludefile=&lt;filePattern&gt;
   -verbose

 Example:
   llblend foo.png

</pre>

### Install on Windows (signed release)

Download `llblend-<version>-x64.zip` from the [release](https://github.com/landenlabs/llblend/releases),
unblock it, extract it, and run `powershell -ExecutionPolicy Bypass -File .\install-msix.ps1`.
`llblend.exe` and its MSIX package are signed with a self-signed `CN=LanDen Labs` certificate, which
the script trusts with one UAC prompt. The package puts the `llblend` command on your PATH.
`uninstall-msix.ps1` removes it again. See [how-to-install.md](how-to-install.md);
`scripts\build-dist.ps1` builds the signed zip locally.
