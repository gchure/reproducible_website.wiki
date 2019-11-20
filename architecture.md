# Project Architecture and Organization

This template uses a standard layout of Jekyll websites, with a few modifications to make it easier to get your code, data, and figures out there for public consumption. The general layout of the project is given below with a brief description of each folder. Detailed descriptions follow as other pages. 

### `_data`
This folder contains an array of data files in [`yaml`]() format, which is a human and computer readable data structure. These files are ... 
* **`about.yaml`** \| Contains information about your project that will appear on the website homepage, including title, authors, abstract, summary, and acknowledgment sections. 
* **`code.yaml`** \| Contains information about the code and data used in your work and the computing environment. 
* **`figures.yaml`** \| Contains information about each figure in your work with descriptions of a) what is shown b) a link to the code used to generate it and c) links to necessary data sets to reproduce the work locally. 
* **`people.yaml`** \| More detailed information about the authors, including position, headshots, links, and institutes. 

### `_includes/`
This folder contains `HTML` files that form the guts of the website. 


> :warning: These files don't need to be edited for a basic usage of this website. They are easy to break, so don't touch unless you know what you are doing.


### `_layouts/`
Contains `HTML` files that define the layout and content formatting of website pages. 

> :warning: These files don't need to be edited for a basic usage of this website. They are easy to break, so don't touch unless you know what you are doing.

### `_site/`
The actual generated website. These folders should **never** be modified. If you modify them, they will be overwritten upon the next build of the website, erasing the hours of your life you spent on getting something centered in the middle of a `div`.

### `assets/`
This folder contains all non-text materials associated with your work. This includes figures, PDFs of your paper,