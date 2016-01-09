To connect to a timer server `garage` to `laptop` across the internet (using `darkmatter.ps.uci.edu` as a stepping stone) use the following steps.

### Garage -> Darkmatter
Connect garage:3000 to darkmatter:3001 via SSH remote port forwarding.  
> "Put `garage` port 3000 on `darkmatter`'s port 3001"

`garage$ ssh -R 3001:localhost:3000 <USER>@darkmatter.ps.uci.edu`

Test this by running the following and confirming that the index page is served to the output file index.html.

`darkmatter$ wget http://localhost:3001/index.html`

### Darkmatter -> Laptop
Connect laptop:3002 to darkmatter:3001 via SSH local port forwarding.  
> "Put `darkmatter`'s port 3001 on `laptop`'s port 3002"

`laptop$ ssh -L 3002:localhost:3001 <USER>@darkmatter.ps.uci.edu`

Test this by going to `http://localhost:3002/index.html` and confirming that the index page is served on the browser.
