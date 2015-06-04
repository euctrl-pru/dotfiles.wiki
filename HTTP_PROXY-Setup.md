1. Create a `.http_proxy` in your HOME directory.
2. Make it readable only for you

   ```bash
   $ chmod go-rwx .http_proxy
   ```
3. write you proxy configuration in `.http_proxy`

   ```bash
   export HTTP_PROXY=https://user:password@pac.eurocontrol.int:9512
   export HTTPS_PROXY=https://user:password@pac.eurocontrol.int:9512
   ```
4. Add the following to your `.bashrc`:

   ```bash
   # proxy auth in case of need
   test -f ~/.http_proxy &&  . ~/.http_proxy
   ```