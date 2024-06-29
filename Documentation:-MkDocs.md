# `Steps`

1. **Install Python**: Run the following command to install Python via Homebrew:
   ```sh
   brew install python
   ```

2. **Verify Installation**: After installation, verify that Python is correctly installed and accessible:
   ```sh
   python3 --version
   ```

3. **Create a Virtual Environment**: Use `python3` instead of `python` to create the virtual environment:
   ```sh
   python3 -m venv venv
   ```

4. **Activate it**: 
   ```sh
   source venv/bin/activate
   ```

5. **Check it python is installed**:
   ```sh
   pip --version
   ```

6. **Install mkdocs**:
   ```sh
   pip install mkdocs-material
   ```

6. **Create mkdocs website**:
   ```sh
   mkdocs new .
   ```
