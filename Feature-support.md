This table shows the availability of features relevant to vim-virtualenv in popular tools:
<table>
  <thead>
    <tr>
      <th>Tool</th>
      <th>Central location of environments</th>
      <th>Project support</th>
      <th>Manage environments separately from projects</th>
      <th>Environments nested in projects</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>venv</td>
      <td>NO</td>
      <td>NO</td>
      <td>N/A</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>virtualenv</td>
      <td>NO</td>
      <td>NO</td>
      <td>N/A</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>virtualenvwrapper</td>
      <td>YES</td>
      <td>YES</td>
      <td>YES</td>
      <td>NO</td>
    </tr>
    <tr>
      <td>pipenv</td>
      <td>OPTIONAL</td>
      <td>YES</td>
      <td>NO</td>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <td>poetry</td>
      <td>OPTIONAL</td>
      <td>YES</td>
      <td>NO</td>
      <td>OPTIONAL</td>
    </tr>
    <tr>
      <td>pyenv-virtualenv</td>
      <td>YES</td>
      <td>YES</td>
      <td>YES</td>
      <td>NO</td>
    </tr>
    <tr>
      <td>tox</td>
      <td>NO</td>
      <td>YES</td>
      <td>NO</td>
      <td>YES</td>
    </tr>
    <tr>
      <td>uv</td>
      <td>NO</td>
      <td>YES</td>
      <td>NO</td>
      <td>YES</td>
    </tr>
  </tbody>
</table>


This table shows the supported features of popular tools in vim-virtualenv:
<table>
  <thead>
    <tr>
      <th>Tool</th>
      <th>Environment detection</th>
      <th>Tool detection</th>
      <th>Central location of environments</th>
      <th>Project detection from environment</th>
      <th>Project detection from filesystem</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>venv</td>
      <td>YES</td>
      <td>YES</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>virtualenv</td>
      <td>YES</td>
      <td>YES</td>
      <td>N/A</td>
      <td>N/A</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>virtualenvwrapper</td>
      <td>YES</td>
      <td>YES</td>
      <td>YES</td>
      <td>YES</td>
      <td>NO</td>
    </tr>
    <tr>
      <td>pipenv</td>
      <td>YES</td>
      <td>NO</td>
      <td>YES</td>
      <td>YES</td>
      <td>NO</td>
    </tr>
    <tr>
      <td>poetry</td>
      <td>YES</td>
      <td>NO</td>
      <td>YES</td>
      <td>WITH NESTED ENVIRONMENT ONLY</td>
      <td>WITH NESTED ENVIRONMENT ONLY</td>
    </tr>
    <tr>
      <td>pyenv-virtualenv</td>
      <td>YES</td>
      <td>IN PROJECT ONLY</td>
      <td>YES</td>
      <td>NO</td>
      <td>YES</td>
    </tr>
    <tr>
      <td>tox</td>
      <td>YES</td>
      <td>YES</td>
      <td>N/A</td>
      <td>YES</td>
      <td>YES</td>
    </tr>
    <tr>
      <td>uv</td>
      <td>YES</td>
      <td>IN PROJECT ONLY</td>
      <td>N/A</td>
      <td>YES</td>
      <td>YES</td>
    </tr>
  </tbody>
</table>


Support notes
-------------

- All of the listed tools utilize or mimic venv or virtualenv environments and
  mostly cannot be properly distinguished from venv or virtualenv.

- virtualenvwrapper and pipenv are the only listed tools that provide a clean
  way to establish a connection from a virtualenv to a project. poetry requires
  hashing names and whatnot. Several tools rely solely on nested virtualenvs.

- pyenv-virtualenv itself does not have a project concept, but `pyenv local`
  can be used to bind a directory to a specific virtual environment via a file
  marker. vim-virtualenv treats such directory as a pyenv project.