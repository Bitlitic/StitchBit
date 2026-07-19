# Third-Party Notices

StitchBit incorporates the third-party components listed below. Each remains
governed by its own license, which takes precedence over StitchBit's LICENSE with
respect to that component. Bitlitic LLC claims no ownership of these components.

This file is provided to satisfy the attribution requirements of the Apache-2.0,
BSD and MIT licenses under which these components are distributed. None of them
restrict commercial or closed-source use.

---

## Embroidery engine (bundled Python runtime)

| Component | Version | License |
|---|---|---|
| NumPy | 2.0.2 | BSD-3-Clause |
| OpenCV (`opencv-python-headless`) | 4.13.0 | Apache-2.0 |
| Shapely | 2.0.7 | BSD-3-Clause |
| Pillow | 11.3.0 | MIT-CMU (HPND) |
| pyembroidery | 1.5.1 | MIT |
| ONNX Runtime | 1.19.2 | MIT |
| fontTools | 4.60.2 | MIT |
| protobuf | 6.33.6 | BSD-3-Clause |
| flatbuffers | 25.12.19 | Apache-2.0 |
| SymPy | 1.14.0 | BSD-3-Clause |
| mpmath | 1.3.0 | BSD-3-Clause |
| coloredlogs | 15.0.1 | MIT |
| humanfriendly | 10.0 | MIT |

The Python runtime itself is distributed under the Python Software Foundation
License. The application executable is produced with PyInstaller; PyInstaller is
licensed GPL-2.0 **with an exception expressly permitting the bundling of its
bootloader with proprietary software**, and that exception is relied upon here.
No PyInstaller code is otherwise incorporated into StitchBit.

## Application shell

| Component | License |
|---|---|
| Tauri | MIT OR Apache-2.0 |
| Rust standard library and crate dependencies | MIT OR Apache-2.0 |
| React | MIT |
| PixiJS | MIT |
| Firebase JavaScript SDK | Apache-2.0 |
| Remaining npm dependencies | MIT, BSD-2-Clause, BSD-3-Clause, Apache-2.0, ISC |

---

## Apache License 2.0 components

OpenCV, flatbuffers and the Firebase JavaScript SDK are licensed under the Apache
License, Version 2.0. You may obtain a copy of the License at:

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed
under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR
CONDITIONS OF ANY KIND, either express or implied. See the License for the
specific language governing permissions and limitations under the License.

## BSD-3-Clause components

NumPy, Shapely, protobuf, SymPy and mpmath are licensed under the 3-clause BSD
license:

> Redistribution and use in source and binary forms, with or without
> modification, are permitted provided that the following conditions are met:
>
> 1. Redistributions of source code must retain the above copyright notice, this
>    list of conditions and the following disclaimer.
> 2. Redistributions in binary form must reproduce the above copyright notice,
>    this list of conditions and the following disclaimer in the documentation
>    and/or other materials provided with the distribution.
> 3. Neither the name of the copyright holder nor the names of its contributors
>    may be used to endorse or promote products derived from this software
>    without specific prior written permission.
>
> THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
> ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
> WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
> DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
> FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
> DAMAGES HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT,
> STRICT LIABILITY, OR TORT ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
> EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## MIT components

pyembroidery, ONNX Runtime, fontTools, coloredlogs, humanfriendly, Tauri, React,
PixiJS and the majority of the npm dependency tree are licensed under the MIT
License:

> Permission is hereby granted, free of charge, to any person obtaining a copy of
> this software and associated documentation files (the "Software"), to deal in
> the Software without restriction, including without limitation the rights to
> use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
> of the Software, and to permit persons to whom the Software is furnished to do
> so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

---

To request the complete license text of any component, contact the address in
README.md.
