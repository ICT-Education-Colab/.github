# Schoolbox.Plugin

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE.md)
[![Schoolbox 22+](https://img.shields.io/badge/Schoolbox-22%2B-008cba.svg)](INSTALL.md)
[![.NET 8.0](https://img.shields.io/badge/.NET-8.0-512bd4.svg)](docs/plugins/student-profile.md)

Unofficial collection of client-side and full-stack plugins that extend **Schoolbox** with branded news cards, slide-out navigation menus, auto-accordions, portrait deterrents, and live Synergetic student profile data for staff.

This repository is a distilled branch of a bespoke framework created at **Presbyterian Ladies' College (PLC)  -  Melbourne**, released with PLC's permission without institution-specific business rules so broader school communities can adopt and extend it.

## Plugins

Most plugins are **Client-Only** and require only a static HTTPS host or CDN. Only **StudentProfile** (excluding its standalone Status Decoder) requires the SQL Server and .NET 8 IIS backend.

| Plugin | Tier | Status | Summary |
| :--- | :--- | :--- | :--- |
| **BrandedNews** | Client-Only | Stable | Topic-branded icon badges and hover feature-image previews for News cards. |
| **BetterMenu** | Client-Only | Stable | Multi-level slide-navigation menu built from Schoolbox Text Box lists. |
| **Accordion** | Client-Only | Stable | Auto-groups consecutive collapsed Text Box components into accordions. |
| **ImageProtect** | Client-Only | Experimental | Canvas rendering, print hiding, and blur-on-unfocus deterrent for student portraits. |
| **StudentProfile** | Full-Stack *(SQL + IIS + JS)* | Stable | Staff-only attendance status, daily schedule, name pronunciation audio, and status symbol tooltips. |

## License & Disclaimer

Licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)**.

> [!NOTE]
> This project is unofficial and is not associated with or endorsed by Schoolbox. Use at your own discretion and verify compliance with your institution's policies.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
