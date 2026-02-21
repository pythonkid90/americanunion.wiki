# Site Clone/Fork Instructions
Although this site is built specifically for my own purposes of the American Union, it is easily runnable and editable on anybody's computer, and can even be hosted. This document gives a walkthrough on how that can be done for POSIX (bash, dash, ash, zsh) or similar-to-POSIX (fish) shell users. Sorry, Powershell guys. This is also assuming you have python installed (at a version greater than 3.12 for guaranteed functionality, I'm not sure if 3.11 or 3.10 will work but 3.9 definitely won't).

## Setup
First, clone the repository using `git clone` in your terminal:

```shell
git clone https://github.com/pythonkid90/americanunion
```

This should create a new `americanunion` directory in your current working directory, which you should then `cd` into, or alternatively open it in your IDE/editor of choice.

```shell
cd americanunion
```

## Installing Dependencies
Next, you must and install dependencies. If you use python globally and `pip install` without a `venv`, then you can install all the dependencies listed in pyproject.toml (sorry you have to do it manually). You can also manually create a `venv` with `python3 -m venv .venv` and manually activate it with `source venv/bin/activate` (activate.fish for fish shell users), and then manually `pip install` the dependencices.

However, an easier way is to install a project manager tool such as `hatch`, `poetry`, or `uv` (you can find these on pip or on their own websites) and run the command to install all packages. For uv, after you install it using `pip install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`, simply run:

```shell
uv sync
```

## Running the Site
Once in the directory, to run the server locally, you can run `app.py`, which can be done in the terminal using the command:

```shell
python3 app.py
```

This will be in developer mode by default, which means any changes you make to the code will edit the site live on your machine, assuming you don't cause a syntax error.

View and interact with the site at `localhost:5000`, although you can change the port in the `app.run()` section at the end of app.py.

To run the production server on your device, you can use the command `gunicorn app:app` and go to `localhost:8000` in your web browser.

## Editing
This site is heavily flexible and customizable with basic programming knowledge, and can still be customized even without any.

To create your own universe, you can edit `data/stats.json` to remove every single union and nation, while keeping the rest of the document (boilerplate). Now go to `whereveryourwebsiteishosted/stats` where you can follow the instructions given to add new rows graphically, and you can of course use the API documented in this wiki to do it more programmatically. To remove all information about the American Union, you can go to all of the HTML files in `templates/` and customize any of the text in there you want, as long as you don't remove any actual scripting (tags), although `index.html` might be an exception and can be modified freely. With more web development knowledge, you can customize the entire thing to your liking by modifying the CSS as well.

## Hosting on Railway
With a bit more technical knowledge, you can even host your custom fork on Railway the same way I have hosted mine. The first step is to create a free account on <railway.com> and go to your dashboard on <railway.app>. You get $5.00 of free credits upon joining, but after 30 days, you will be forced to downgrade to $1.00 of credits per month or pay up, but that is okay for a small hobby project.

You must also host your site on GitHub, which will require a GitHub account, but even if you do not know what Git or GitHub is, you should still be able to create a new repository on the website and select your custom website's local folder.

Once in your Railway dashboard, create a new project from GitHub and configure your account if you haven't already. Then, select the repository of your website, and it should automatically deploy. However, you will also need to create a new volume in the project settings if you want your data on the website to persist even after you update it. Put the volume path at `/app/data`.
