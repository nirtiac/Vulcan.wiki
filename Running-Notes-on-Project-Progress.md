## Porting to Python 3
- Decided to use these instructions: https://docs.python.org/3/howto/pyporting.html
- Noted [here](http://python-future.org/compatible_idioms.html) that you're going to need to deal with all string literals manually
- A good summary of how to write Python3 is here: http://python-future.org/compatible_idioms.html 
- Should run in stages to get a workable diff http://python-future.org/automatic_conversion.html 
- really need to find out what "mostly unchanged" really means
- You'll need to be checking that people write stuff in Py3
- can confirm you can use all packages through https://pypi.org/project/caniusepython3/ 
- use tox for CI https://pypi.org/project/tox/ if travis: https://stackoverflow.com/questions/37016688/how-to-run-tox-with-travis-ci 
- this looks like a good project to get inspiration from in terms of tests etc.