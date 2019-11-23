
# The workflow

## Major steps in work process
* Set up you system (see [Installation Guide](Installation))
* Sign off book in Fidus Writer 
* Download HTML book files
* Process HTML files to MD locally
* Test the files


* Enable the MD files to be used in the Jekyll static website publishing system
* Make use of the 'Just the docs' Jekyll layout template
* Preview the site locally
* Send publication to GitHub and GitHub pages
* Rinse Repeat


# Sign off book in Fidus Writer
  1. The name of the files should be set up properly

# Download HTML book files
  1. Go to the Fidus Project book page
  2. Select the book
  3. Export selected book as html
  4. Save book in your local copy of the repo in the folder Lehrbuch_oegd_rescript/ with the name lehrbuch-ffentlicher-gesundheitsdienst.html.zip 
  
# Process HTML files to MD 
  1. Open up the R-Script automate_fidus_jekyll_book.R in R
  2. Run the script (it processes the html files, makes them into files with a yml header, and copys them to the docs/ folder)

# Test the webpage
  1. Check locally if everything is working fine with _bundle exec jekyll serve -l -o_ in the console in the root directory
  
# Push to Github
  1. Push you local repo to github with _git push origin master_ or the equivalent in Atom/Github Desktop





## Additional publishing support work

* Metadata
* GitHub files and considerations etc

## Vivliostyle Book-in-Browser Paginated CSS book website

To be done next