# Keycumber* HOWTO

> (*) keycumber stands for Keywords Combinator 🤓

## Step 1

Create your KWs lists on a GSheet.
There should be no headers.

<img src="img/step_1_destinations.png" width="50%" alt="destinations GSheet"/>

<img src="img/step_1_modifiers.png" width="50%" alt="modifiers GSheet"/>

## Step 2

Download both lists in separate CSV files (`.csv`).

![download GSheet](img/step_2_csv_download.png)

## Step 3

Rename your `.csv` files to: `destinations.csv` & `modifiers.csv`

## Step 4

Open your terminal (click on the launchpad icon in your Dock and type Terminal in the search bar).

## Step 5 (only needs to be done once)

Install the program by copy/paste-ing these 3 commands one after the other (the first command might take a few minutes to be completed):

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

....and press enter

```sh
brew install python
```

.....and press enter

```sh
pip3 install -U keycumber
# this command also updates keycumber to newer version
# this is useful if you've reported and a bug and it got fixed
```

....and press enter

## Step 6

Copy/Paste this command to your Terminal and press enter:

```sh
keycumber -d ~/Downloads/destinations.csv -m ~/Downloads/modifiers.csv -o ~/Documents/output/
```

## Step 7

After pressing enter this line will appear:

```txt
Max number of rows to include in the output file(s). [inf]:
```

> **Note**: This command enables you to specify if you want your list to be broken down in multiples files. For example, if you're using the tool [kwfinder](https://kwfinder.com/) to run SV analysis, it limits the import to 700 KWs. Thanks to this command you can beak down your list into multiple files containing 700 rows each. Let's say you want to limit the number of rows, you just need to type 700 and press enter.

```txt
Max number of rows to include in the output file(s). [inf]: 700
```

_You can put the number you want and it will automatically create several .csv files as an output. _If you don’t need to specify a number just press enter_._

## Step 8

After pressing enter, this command will appear:

```txt
Mode (destination_first, modifier_first, both) [destination_first]:
```

> **Note**: This command enables you to specify in which order you want your keywords to be matched.
> - `destination_first` = **costa rica** family holiday, **costa rica** beach holiday…
> - `modifier_first` = **family holiday** costa rica, **beach holiday** costa rica...
> - `both` = well... both (😎) -  costa rica family holiday,  costa rica beach holiday, family holiday costa rica, beach holiday costa rica...

_If you don’t specify an order just press enter and `destination_first` will be used as default._

## Step 9

You’re done! 🚀You should see a green confirmation message appearing in your Terminal giving you the path where to find your combined keywords' list:

```diff
+ Keywords successfully combined. Output stored in /Users/eleonorecodjo-sauvage/Documents/output.csv
```

![output single file](img/step_9_output.png)

> **Note**: If you have set a number of rows in step 7, you will find in your Documents folder an **“output” folder** with your multiple kws lists containing a max of 700 kws each.

![download GSheet](img/step_9_output_folder.png)

## Pro Tips

- `-d path_to_your_file.csv` = your ‘destinations.csv’ file.
- `-m path_to_your_file.csv` = your ‘modifiers.csv’ file.
- `path_to_your_file.csv` = from where the program will pull your .csv kws files.
- `-o ~/Documents/output/` = where you want your final file (aka combined kws list) to be stored. In this example it will be stored in the ‘Documents’ folder of your computer. If you want your final document to be stored in another place just swap ‘Documents’ for: **Desktop** or **Downloads** in the command line (_use the arrows keys of your keyboard to go up and down the command line_). eg:

    ```sh
    keycumber -d ~/Downloads/destinations.csv -m ~/Downloads/modifiers.csv -o ~/Desktop/output/
    ```

- You won't always need to match destinations with modifiers, sometimes you will need to match modifiers with modifiers (ie. solo holiday senior). But to make it more convenient when you copy/paste the command, you can rename your files in order to always have 1 file called "destinations.csv" and 1 file called "modifiers.csv". When matching 2 modifiers together, it's up to you to decide which modifier you will put in the "destinations.csv" file. Since you can specify in which order you want to mix and match your kws (see step 8), it does not really matter!
