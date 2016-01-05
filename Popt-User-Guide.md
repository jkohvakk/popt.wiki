# Purpose

popt (power of plain text) is a small tool for converting Robot Framework output.xml files into human-readable plain text logfiles.

# Installation

Easiest is to install popt with pip. Just type

    pip install [--pre] popt

If you are behind a proxy, you need to do proper proxy settings. Also, you may need to do this as super user.

Alternative way is to checkout the sources and run

    python setup.py install

# Usage

Popt provides only one script - popt:

    usage: popt [-h] [--skip-timestamps] [--width WIDTH] filename
    
    Convert Robot Framework output.xml to human-readable textual log
    
    positional arguments:
      filename              Path to output.xml file
    
    optional arguments:
      -h, --help            show this help message and exit
      --skip-timestamps, -T
                            Omit all timestamps from textual log (helps in diffing
                            logs)
      --width WIDTH         Display width in characters. Default is 120.

Resulting textual log is printed to sys.stdout. Skipping timestamps is useful if you want to make diffs of two different test runs.

