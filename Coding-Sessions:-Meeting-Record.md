# Meeting Record 1
### Date: 2021-06-01
### Participants: PMR, Shweata, Chaitanya, Sagar, Radhu
### Key Points
- Changes were made to [`ami_gui.py`](https://github.com/petermr/openDiagram/blob/master/physchem/python/ami_gui.py) and `search_lib.py` in order to add functionality to the pre-existing code.
- PMR talked about the importance of debugging and logging in python.
- Different development methodologies were discussed, pair programming being the primary one. Test-driven development was also discussed briefly.
- `ami_gui.py` was tested with different ami dictionaries (such as plant activity and plant compound). A python dictionary was created to store the data about hits/matches and where they occur in different ctrees and sections, which was then printed out. We used `icecream`, a python package to pretty-print the python dictionary we created earlier. 
- The next step would be to store the data on hits in a `.xml` or `.json` format. 

### Immediate Tasks
- Radhu and others: Smoke test the latest `ami_gui.py`
- Chaitanya: Explore `pygetpapers`

