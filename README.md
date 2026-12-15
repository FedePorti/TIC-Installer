# TIC-Installer
Installer for TIC: Transformer Inrush Current

# ⚡ TIC: Transformer Inrush Current

Software for transformer and shunt reactor inrush current calculation.

### 📦 Download

➡️ [Download Installer (v1.4.1.0)](https://github.com/FedePorti/TIC-Installer/releases/download/v1.4.1.0/TIC.Setup.1.4.1.0.exe)

Run **TIC Setup 1.4.1.0.exe** and follow the wizard (English, Spanish or Portuguese). It installs over a previous version; if TIC 1.0 is installed, the installer removes it first. Your files in C:\TIC are kept.

⚠️ The installer is not digitally signed. When you download it, your browser may warn that the file is not commonly downloaded: choose **Keep**. When you run it, Windows may show **"Windows protected your PC"**: click **More info** and then **Run anyway**.

### 🛠️ Requirements
- Windows 10 or 11 (64-bit)
- Nothing else: .NET is included in the installer

### 📖 User manual
The user manual (English, Spanish and Portuguese) is installed with TIC and opens from **Help > User Manual**.

### 🆕 What's new in 1.4.1.0
- Fix: a comma typed or pasted in a number box is changed to a point. Before, "0,8" was read as 8, so in a box with an upper limit (such as the Residual Induction Factor, from 0.01 to 1) a correct value was marked in red.
- User manual updated.

### What's new in 1.4.0.0
- New **Help > Scaling** screen, to choose how the screens fit the monitor: **Automatic** (as before: they adapt to the resolution and the Windows scaling), **Manual** (your own X and Y factors, the same on every monitor) or **No Scaling** (only the Windows scaling).
- Messages and warnings follow the theme, with the buttons in the language of TIC.
- **User Manual**, **Log Files** and **About** are also at the right of the menu bar, as icon-only buttons.
- The look (**Classic** or **Fluent**) is applied the next time TIC is opened: changing it with TIC open left the text blurry. The mode (Light, Dark or Same as Windows) still changes at once.
- Fix: the missing-data warning showed "({0})" instead of the unit of the air inductance.
- User manual updated.

### What's new in 1.3.0.0
- Dark mode: a new **Theme** menu to choose the look, **Classic** or **Fluent** (the Windows 11 style), and the mode, **Light**, **Dark** or **Same as Windows** (it follows the light or dark mode of Windows). TIC remembers the choice. The charts and the notes follow the theme; the Excel report is always light.
- Disabled menu items show their icon in gray.
- **About TIC** lists the third-party components (Fluent UI System Icons and OxyPlot) with their MIT licenses.
- User manual updated.

### What's new in 1.2.3.0
- New menu icons, sharper on any screen: they are drawn for the size at which they are shown.
- User manual updated.

### What's new in 1.2.2.0
- Input errors: a box no longer stays marked in red after the value is corrected, or after the value it is compared with changes (rated and saturation flux density, inner and outer diameter).
- The error mark is now a small circle on the top right corner of the box, and the error message is also shown as the tip of the box.

### What's new in 1.2.1.0
- Reactors: the core section is no longer shown or required, because the reactor calculation does not use it.
- User manual updated.

### What's new in 1.2.0.0
- Shunt reactors: new **Reactor** option, with its own model (the magnetizing current is not neglected and there is no remanence).
- Reactors are calculated at the rated and at the maximum operating voltage (Vmax), side by side, with their charts and an extra sheet in the Excel report.
- The rated inductance is shown, calculated from the power and the voltage, with Xair (Lair / Lnom) in its tip.
- New example: Example Reactor.
- User manual updated, with a chapter on reactors.
- Sharper notes on high-resolution screens.
- Fixes: the line current no longer shows NaN in a new file, and the horizontal scroll bar stays at the bottom of the window.

### ℹ️ About
Developed by **Federico Portillo**  
[TIC Software](https://github.com/FedePorti)

### 📄 License Agreement
By downloading or installing this software, you agree to the  
[End User License Agreement (EULA)](https://github.com/FedePorti/TIC-Installer/releases/download/v1.4.1.0/TIC_EULA.rtf).

**Main points:**
- ✅ Free for personal and educational use  
- 🚫 Commercial use prohibited without prior written authorization  
- 🚫 Redistribution, reverse engineering, or modification is not allowed  
- ⚠️ Software provided “as is”, without any warranty  
- 💾 Use at your own risk
  
### EULA – Transformer Inrush Current (TIC)
(English / Español / Português)

**ENGLISH VERSION**

End User License Agreement (EULA)
for TIC: Transformer Inrush Current
1. License Grant
This software, TIC: Transformer Inrush Current (“the Software”), is provided free of charge for personal and educational use only. The Author retains all rights, title, and ownership of the Software.
2. Restrictions
You may not:
- Reverse engineer, decompile, disassemble, or modify the Software.
- Redistribute, sell, or sublicense the Software in any form.
- Use the Software for commercial purposes without the prior written consent of the Author.
3. Source Code
The source code of the Software is proprietary and not distributed. No part of the source code may be accessed, copied, or reproduced.
4. Disclaimer of Warranty
The Software is provided “as is”, without warranty of any kind, express or implied. The user assumes full responsibility for any risk arising from the use of the Software.
5. Limitation of Liability
In no event shall the Author be liable for any damages arising out of the use or inability to use the Software, including but not limited to loss of data, loss of profit, or hardware damage.
6. Updates and Modifications
The Author reserves the right to update, modify, or discontinue the Software at any time without prior notice.
7. Jurisdiction
This agreement shall be governed by and construed in accordance with the laws of the country of origin of the Author.

**VERSIÓN EN ESPAÑOL**

Acuerdo de Licencia de Usuario Final (EULA)
para TIC: Transformer Inrush Current
1. Concesión de Licencia
El software TIC: Transformer Inrush Current (“el Software”) se proporciona de forma gratuita para uso personal y educativo únicamente. El Autor conserva todos los derechos, títulos y propiedad del Software.
2. Restricciones
No está permitido:
- Realizar ingeniería inversa, descompilar, desensamblar o modificar el Software.
- Redistribuir, vender o sublicenciar el Software en ninguna forma.
- Utilizar el Software con fines comerciales sin autorización escrita del Autor.
3. Código Fuente
El código fuente del Software es propiedad del Autor y no se distribuye. No se permite acceder, copiar ni reproducir ninguna parte del mismo.
4. Exención de Garantía
El Software se proporciona “tal cual”, sin garantía de ningún tipo, expresa o implícita. El usuario asume toda la responsabilidad por el uso del Software y los posibles riesgos asociados.
5. Limitación de Responsabilidad
En ningún caso el Autor será responsable por daños derivados del uso o imposibilidad de uso del Software, incluyendo, entre otros, pérdida de datos, de beneficios o daños a equipos.
6. Actualizaciones y Modificaciones
El Autor se reserva el derecho de actualizar, modificar o discontinuar el Software en cualquier momento sin previo aviso.
7. Jurisdicción
Este acuerdo se regirá e interpretará de acuerdo con las leyes del país de origen del Autor.

**VERSÃO EM PORTUGUÊS**

Contrato de Licença de Usuário Final (EULA)
para TIC: Transformer Inrush Current
1. Concessão de Licença
O software TIC: Transformer Inrush Current (“o Software”) é fornecido gratuitamente para uso pessoal e educacional apenas. O Autor mantém todos os direitos, títulos e propriedade sobre o Software.
2. Restrições
É proibido:
- Realizar engenharia reversa, descompilar, desmontar ou modificar o Software.
- Redistribuir, vender ou sublicenciar o Software de qualquer forma.
- Utilizar o Software para fins comerciais sem autorização prévia e por escrito do Autor.
3. Código-Fonte
O código-fonte do Software é propriedade do Autor e não é distribuído. Nenhuma parte do código pode ser acessada, copiada ou reproduzida.
4. Isenção de Garantia
O Software é fornecido “como está”, sem qualquer tipo de garantia, expressa ou implícita. O usuário assume total responsabilidade pelo uso e pelos riscos associados ao Software.
5. Limitação de Responsabilidade
Em nenhuma circunstância o Autor será responsável por quaisquer danos resultantes do uso ou da impossibilidade de uso do Software, incluindo, sem limitação, perda de dados, lucros ou danos a equipamentos.
6. Atualizações e Modificações
O Autor reserva-se o direito de atualizar, modificar ou descontinuar o Software a qualquer momento sem aviso prévio.
7. Jurisdição
Este acordo será regido e interpretado de acordo com as leis do país de origem do Autor.
