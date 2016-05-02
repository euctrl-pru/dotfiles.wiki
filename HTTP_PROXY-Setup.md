On you Windows PC, set you proxy environment variables, `http_proxy` and `https_proxy`, up once and for all (well, until you will have to change your PC password):

1. find the panel where to [edit the environment variable](https://github.com/euctrl-pru/dotfiles/wiki/PATH-setup#findeditenv)
1. if `http_proxy` or `https_proxy` does not yet exist, create it, i.e. press `New` button
1. set each of the `http_proxy` and `https_proxy` variables value to (**Note**: `https://`)

   ```txt
     https://user:password@pac.eurocontrol.int:9512
   ```

   of course use as `id` you PC account id (without the Domain [i.e. `SKY`]), and as `password` you PC account password