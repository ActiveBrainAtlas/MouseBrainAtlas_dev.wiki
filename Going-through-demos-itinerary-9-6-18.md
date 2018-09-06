### Current Itinerary

1. Make a copy of the demo repository in the _dev repository.
2. Write up your plan of work on the wiki in the _dev repository.
3. Adapt the configuration so that it works with the official data bucket.
    - This may take a few hours, a fair amount of the code won't be happy if the file structure is changed
4. Run Each script on each old brain using AWS/EC2 and compare the result to the old result.
5. Document how to run the script.

Some things to remember (for Alex). The code will change in the near future!! Yuncong plans to merge this with the repo under review himself and will undoubtedly make tweaks to parts of the code. I will likely need to override any changes I make now once he finished doing that. Additionally, keep an eye on all his documentation files and port over any changes AFTER he merges with the main repo.

### General Information

5 major steps in the pipeline.
- Preprocessing
- Detection
- Registration
- Visualization
- Building Atlas

Available demos can be found at [the DemoComplete.md document](https://github.com/ActiveBrainAtlas/MouseBrainAtlas_dev/blob/master/doc/DemoComplete.md). Just for clarification demos are 90% of what the scripts will be, just hard coded to refer to specific examples.

There are currently 3: 
- The preprocessing demo [incomplete]
- The computing patch features demo
- The generating probability volumes demo

### Plan of Work

Run through the patch feature demo. Annotate it, make a write up in here.
Run through the generate probability volume demo. Annotate it, make a write up in here.