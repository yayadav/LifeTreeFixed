LIFE TREE

Files
- index.html        the app
- species_list.csv  the data (442,873 species, 24.5 MB)

Run it
Upload both files to the same folder of your GitHub repo (Add file > Upload files) and open the GitHub Pages
address in Safari. species_list.csv is under GitHub's 25 MB web-upload limit. To add it to the Home Screen:
Share > Add to Home Screen. The page loads species_list.csv on startup. If it can't, use the "Choose species_list.csv"
button in the Data panel.

CSV columns
scientific_name, common_name, kingdom, order, family, source
Tree levels: Life > kingdom > order > family > genus > species. The genus is taken from the first word of the name.
Rows with no order and no family (birds and reptiles) go under "Unplaced" in their kingdom.
source codes: W = Plants of the World Online (WCVP), A = AMR package (LPSN / MycoBank),
M = Mammal Diversity Database, S = species-names-dataset
