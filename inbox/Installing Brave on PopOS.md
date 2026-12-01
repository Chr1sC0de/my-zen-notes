# Installing Brave on PopOS

## Post-Install PopOS 26.04 (No GPU)

PopOS runs wayland so we need to alias the command to configure the browser to not use gpu and use wayland

```bash
grep -q "alias brave-browser\=" ~/.bashrc || 
  echo alias brave-browser=\'brave-browser --disable-gpu --ozone-platform=wayland\' >> ~/.bashrc
```
