On your Raspberry Pi or the system that you want to setup DDNS for webobservatory.me, download the noipy tool.

    git clone https://github.com/eugenesiow/noipy.git

Enter the directory of the noipy tool.

    cd noipy/

Install the noipy tool. Enter your sudo password if prompted.

    sudo python setup.py install

You should now be able to access noipy from bash.

    noipy --help

You now need to find the API key from the subdomain you have added on webobservatory.me. After you have your API key, store the information (Replace {YOUR_API_KEY} with your API Key). `e.g. noipy --store --username 449565c5-2a30-43d3-8c65-ec95d6a1 --provider wo`

    noipy --store --username {YOUR_API_KEY} --provider wo

Now try running noipy to update your subdomain. Replace {YOUR_SUBDOMAIN} with the subdomain tied to your API Key.

    noipy -n {YOUR_SUBDOMAIN}.webobservatory.me --provider wo

You should receive the message `SUCCESS: DNS hostname successfully updated.`. If you are behind a home router you might need to do a port forwarding of which [portforward.com](http://portforward.com/) is the recommended resource for many different routers.