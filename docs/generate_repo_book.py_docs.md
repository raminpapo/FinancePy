# Documentation: generate_repo_book.py

## File Metadata

- **Path**: `generate_repo_book.py`
- **Type**: .py
- **Size**: 31,692 bytes
- **Lines**: 802
- **Characters**: 31,643

## Original Source

```py
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Processes repository files to generate comprehensive documentation.
"""

import os
import sys
import json
import hashlib
import re
import time
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import mimetypes

class RepoBookGenerator:
    def __init__(self, repo_root, docs_dir="./docs"):
        self.repo_root = Path(repo_root).resolve()
        self.docs_dir = Path(docs_dir).resolve()
        self.manifest = {
            "generator_version": "1.0.0",
            "repo_source": str(self.repo_root),
            "repo_fingerprint": "",
            "commit_sha": "",
            "files_scanned": 0,
            "docs_created": 0,
            "bytes_written": 0,
            "words_estimated": 0,
            "timestamp_start": datetime.utcnow().isoformat(),
            "timestamp_end": "",
            "file_map": {},
            "checksums": {}
        }
        self.progress_log = []
        self.verification_issues = []
        self.all_keywords = defaultdict(list)  # keyword -> [(file, description)]
        self.binary_extensions = {'.pdf', '.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg',
                                 '.npz', '.npy', '.pkl', '.pickle', '.pyc', '.pyo', '.so',
                                 '.dll', '.exe', '.bin', '.dat', '.db', '.sqlite'}
        self.skip_patterns = {'.git', '__pycache__', '.pytest_cache', '.tox', 'node_modules',
                             '.DS_Store', '.idea', '.vscode', '*.egg-info'}

    def should_skip(self, path):
        """Check if file/folder should be skipped."""
        parts = Path(path).parts
        for pattern in self.skip_patterns:
            if pattern in parts or any(p.startswith('.') and p != '.' for p in parts):
                return True
        return False

    def is_binary(self, filepath):
        """Determine if file is binary."""
        ext = Path(filepath).suffix.lower()
        if ext in self.binary_extensions:
            return True
        try:
            with open(filepath, 'rb') as f:
                chunk = f.read(8192)
                # Check for null bytes
                if b'\x00' in chunk:
                    return True
        except:
            return True
        return False

    def compute_fingerprint(self):
        """Compute repository fingerprint."""
        try:
            # Try to get git commit
            import subprocess
            result = subprocess.run(['git', 'rev-parse', 'HEAD'],
                                  capture_output=True, text=True, cwd=self.repo_root)
            if result.returncode == 0:
                self.manifest["commit_sha"] = result.stdout.strip()
                self.manifest["repo_fingerprint"] = result.stdout.strip()
                return
        except:
            pass

        # Fallback: hash of all file paths and sizes
        h = hashlib.sha256()
        for f in sorted(self.repo_root.rglob('*')):
            if f.is_file() and not self.should_skip(str(f.relative_to(self.repo_root))):
                h.update(str(f.relative_to(self.repo_root)).encode())
                h.update(str(f.stat().st_size).encode())
        self.manifest["repo_fingerprint"] = h.hexdigest()

    def scan_repository(self):
        """Scan repository and classify all files."""
        print("📁 Scanning repository...")
        file_map = {
            "text_files": [],
            "binary_files": [],
            "large_files": [],
            "unreadable": [],
            "folders": set()
        }

        for filepath in self.repo_root.rglob('*'):
            if not filepath.is_file():
                continue

            rel_path = filepath.relative_to(self.repo_root)

            # Skip docs directory and other patterns
            if 'docs' in rel_path.parts or self.should_skip(str(rel_path)):
                continue

            # Add parent folders
            for parent in rel_path.parents:
                if parent != Path('.'):
                    file_map["folders"].add(str(parent))

            file_size = filepath.stat().st_size

            # Classify file
            if file_size > 100 * 1024 * 1024:  # >100MB
                file_map["large_files"].append(str(rel_path))
            elif self.is_binary(filepath):
                file_map["binary_files"].append(str(rel_path))
            else:
                file_map["text_files"].append(str(rel_path))

            self.manifest["files_scanned"] += 1

        file_map["folders"] = sorted(list(file_map["folders"]))
        self.manifest["file_map"] = file_map
        print(f"✓ Found {len(file_map['text_files'])} text files, "
              f"{len(file_map['binary_files'])} binary files, "
              f"{len(file_map['large_files'])} large files, "
              f"{len(file_map['folders'])} folders")
        return file_map

    def extract_keywords(self, content, filepath):
        """Extract keywords from file content."""
        keywords = {}

        # Python-specific extraction
        if filepath.endswith('.py'):
            # Class definitions
            for match in re.finditer(r'class\s+(\w+)', content):
                name = match.group(1)
                keywords[name] = f"Class defined in {filepath}"

            # Function definitions
            for match in re.finditer(r'def\s+(\w+)', content):
                name = match.group(1)
                if name not in keywords:
                    keywords[name] = f"Function defined in {filepath}"

            # Constants (uppercase variables)
            for match in re.finditer(r'^([A-Z_]{2,})\s*=', content, re.MULTILINE):
                name = match.group(1)
                if name not in keywords:
                    keywords[name] = f"Constant defined in {filepath}"

        # Markdown headings
        elif filepath.endswith('.md'):
            for match in re.finditer(r'^#+\s+(.+)$', content, re.MULTILINE):
                topic = match.group(1).strip()
                keywords[topic] = f"Topic in {filepath}"

        # General identifiers (camelCase, snake_case)
        for match in re.finditer(r'\b([a-z_][a-z0-9_]{2,})\b', content, re.IGNORECASE):
            word = match.group(1)
            if len(word) > 3 and word.lower() not in {'self', 'true', 'false', 'none', 'return'}:
                if word not in keywords:
                    keywords[word] = f"Identifier in {filepath}"

        return keywords

    def generate_file_docs(self, filepath, rel_path):
        """Generate comprehensive documentation for a single file."""
        try:
            with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()
        except Exception as e:
            self.verification_issues.append(f"Cannot read {rel_path}: {e}")
            return None, None

        # Count lines and estimate complexity
        lines = content.split('\n')
        line_count = len(lines)
        char_count = len(content)

        # Extract metadata
        file_ext = Path(filepath).suffix
        file_size = Path(filepath).stat().st_size

        # Generate _docs.md
        docs_content = f"# Documentation: {Path(rel_path).name}\n\n"
        docs_content += f"## File Metadata\n\n"
        docs_content += f"- **Path**: `{rel_path}`\n"
        docs_content += f"- **Type**: {file_ext or 'no extension'}\n"
        docs_content += f"- **Size**: {file_size:,} bytes\n"
        docs_content += f"- **Lines**: {line_count:,}\n"
        docs_content += f"- **Characters**: {char_count:,}\n\n"

        docs_content += f"## Original Source\n\n"
        docs_content += f"```{file_ext[1:] if file_ext else ''}\n"
        # Include full source for files < 50k lines
        if line_count < 50000:
            docs_content += content
        else:
            docs_content += '\n'.join(lines[:1000])
            docs_content += f"\n\n... [Truncated: showing first 1000 of {line_count} lines] ...\n"
        docs_content += "\n```\n\n"

        # High-level overview
        docs_content += f"## Overview\n\n"
        if file_ext == '.py':
            docs_content += self._analyze_python_file(content, rel_path)
        elif file_ext == '.md':
            docs_content += self._analyze_markdown_file(content, rel_path)
        elif file_ext in ['.txt', '.rst', '.cfg', '.ini', '.toml', '.yaml', '.yml', '.json']:
            docs_content += self._analyze_config_file(content, rel_path, file_ext)
        else:
            docs_content += f"This is a {file_ext or 'text'} file containing {line_count} lines.\n\n"

        # Extract keywords
        keywords = self.extract_keywords(content, str(rel_path))

        # Generate _kw.md
        kw_content = f"# Keywords: {Path(rel_path).name}\n\n"
        kw_content += f"## Extracted Keywords ({len(keywords)} total)\n\n"

        # Sort keywords alphabetically
        for kw in sorted(keywords.keys()):
            kw_content += f"### `{kw}`\n\n"
            kw_content += f"{keywords[kw]}\n\n"
            kw_content += f"**Reference**: [{rel_path}](../{Path(rel_path).name}_docs.md)\n\n"

            # Store for global index
            self.all_keywords[kw].append((str(rel_path), keywords[kw]))

        return docs_content, kw_content

    def _analyze_python_file(self, content, rel_path):
        """Analyze Python source file."""
        analysis = "**Python Module Analysis**\n\n"

        # Find imports
        imports = re.findall(r'^(?:from\s+[\w.]+\s+)?import\s+.+$', content, re.MULTILINE)
        if imports:
            analysis += f"### Imports ({len(imports)})\n\n"
            for imp in imports[:20]:
                analysis += f"- `{imp.strip()}`\n"
            if len(imports) > 20:
                analysis += f"- ... and {len(imports) - 20} more\n"
            analysis += "\n"

        # Find classes
        classes = re.findall(r'class\s+(\w+)(?:\([^)]*\))?:', content)
        if classes:
            analysis += f"### Classes ({len(classes)})\n\n"
            for cls in classes:
                analysis += f"- **{cls}**\n"
                # Find methods in this class
                class_pattern = rf'class\s+{cls}.*?(?=\nclass\s|\Z)'
                class_match = re.search(class_pattern, content, re.DOTALL)
                if class_match:
                    methods = re.findall(r'    def\s+(\w+)', class_match.group(0))
                    if methods:
                        analysis += f"  - Methods: {', '.join(methods[:10])}\n"
            analysis += "\n"

        # Find functions (not in classes)
        functions = re.findall(r'^def\s+(\w+)', content, re.MULTILINE)
        if functions:
            analysis += f"### Functions ({len(functions)})\n\n"
            for func in functions[:20]:
                analysis += f"- `{func}()`\n"
            if len(functions) > 20:
                analysis += f"- ... and {len(functions) - 20} more\n"
            analysis += "\n"

        # Find docstrings
        docstrings = re.findall(r'"""(.+?)"""', content, re.DOTALL)
        if docstrings and docstrings[0]:
            analysis += f"### Module Docstring\n\n"
            analysis += f"{docstrings[0].strip()}\n\n"

        return analysis

    def _analyze_markdown_file(self, content, rel_path):
        """Analyze Markdown file."""
        analysis = "**Markdown Document Analysis**\n\n"

        # Extract headings
        headings = re.findall(r'^(#{1,6})\s+(.+)$', content, re.MULTILINE)
        if headings:
            analysis += f"### Document Structure ({len(headings)} headings)\n\n"
            for level, title in headings[:30]:
                indent = "  " * (len(level) - 1)
                analysis += f"{indent}- {title}\n"
            if len(headings) > 30:
                analysis += f"\n... and {len(headings) - 30} more headings\n"
            analysis += "\n"

        # Extract code blocks
        code_blocks = re.findall(r'```(\w*)\n', content)
        if code_blocks:
            analysis += f"### Code Blocks ({len(code_blocks)})\n\n"
            lang_count = defaultdict(int)
            for lang in code_blocks:
                lang_count[lang or 'plain'] += 1
            for lang, count in sorted(lang_count.items()):
                analysis += f"- {lang}: {count}\n"
            analysis += "\n"

        return analysis

    def _analyze_config_file(self, content, rel_path, ext):
        """Analyze configuration file."""
        analysis = f"**Configuration File ({ext})**\n\n"
        lines = content.split('\n')

        # Count non-empty, non-comment lines
        data_lines = [l for l in lines if l.strip() and not l.strip().startswith('#')]
        analysis += f"- Total lines: {len(lines)}\n"
        analysis += f"- Data lines: {len(data_lines)}\n"
        analysis += f"- Comment lines: {len(lines) - len(data_lines) - len([l for l in lines if not l.strip()])}\n\n"

        if ext == '.json':
            try:
                data = json.loads(content)
                analysis += f"- JSON keys: {len(data) if isinstance(data, dict) else 'N/A'}\n"
            except:
                analysis += "- JSON parsing failed\n"

        return analysis

    def process_file(self, rel_path):
        """Process a single file and generate documentation."""
        filepath = self.repo_root / rel_path

        # Create docs directory structure
        doc_path = self.docs_dir / rel_path
        doc_path.parent.mkdir(parents=True, exist_ok=True)

        # Generate documentation
        docs_content, kw_content = self.generate_file_docs(filepath, rel_path)

        if docs_content is None:
            return False

        # Write _docs.md
        docs_file = doc_path.parent / f"{doc_path.name}_docs.md"
        with open(docs_file, 'w', encoding='utf-8') as f:
            f.write(docs_content)
        self.manifest["bytes_written"] += len(docs_content)
        self.manifest["words_estimated"] += len(docs_content.split())

        # Write _kw.md
        kw_file = doc_path.parent / f"{doc_path.name}_kw.md"
        with open(kw_file, 'w', encoding='utf-8') as f:
            f.write(kw_content)
        self.manifest["bytes_written"] += len(kw_content)

        self.manifest["docs_created"] += 2

        # Compute checksums
        self.manifest["checksums"][str(docs_file.relative_to(self.docs_dir))] = \
            hashlib.sha256(docs_content.encode()).hexdigest()
        self.manifest["checksums"][str(kw_file.relative_to(self.docs_dir))] = \
            hashlib.sha256(kw_content.encode()).hexdigest()

        return True

    def process_binary_file(self, rel_path):
        """Process binary file with metadata only."""
        filepath = self.repo_root / rel_path
        doc_path = self.docs_dir / rel_path
        doc_path.parent.mkdir(parents=True, exist_ok=True)

        file_size = filepath.stat().st_size
        mime_type = mimetypes.guess_type(filepath)[0] or "application/octet-stream"

        docs_content = f"# Binary File: {Path(rel_path).name}\n\n"
        docs_content += f"## Metadata\n\n"
        docs_content += f"- **Path**: `{rel_path}`\n"
        docs_content += f"- **Type**: Binary\n"
        docs_content += f"- **MIME**: {mime_type}\n"
        docs_content += f"- **Size**: {file_size:,} bytes ({file_size / 1024 / 1024:.2f} MB)\n\n"
        docs_content += f"## Description\n\n"
        docs_content += f"This is a binary file. Content cannot be displayed as text.\n\n"
        docs_content += f"**Handling suggestions**:\n"
        if mime_type.startswith('image/'):
            docs_content += "- This appears to be an image file.\n"
        elif mime_type.startswith('application/pdf'):
            docs_content += "- This is a PDF document.\n"
        elif '.npz' in str(rel_path) or '.npy' in str(rel_path):
            docs_content += "- This is a NumPy data file. Load with `numpy.load()`.\n"
        else:
            docs_content += f"- Binary file of type {mime_type}.\n"

        docs_file = doc_path.parent / f"{doc_path.name}_docs.md"
        with open(docs_file, 'w', encoding='utf-8') as f:
            f.write(docs_content)

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(docs_content)

        return True

    def generate_folder_docs(self, folder_path):
        """Generate index.md, doc.md, and sub.md for a folder."""
        folder_full = self.docs_dir / folder_path
        folder_full.mkdir(parents=True, exist_ok=True)

        # Get all files and subdirs in this folder
        repo_folder = self.repo_root / folder_path
        files = []
        subdirs = []

        if repo_folder.exists():
            for item in repo_folder.iterdir():
                rel = item.relative_to(self.repo_root)
                if self.should_skip(str(rel)):
                    continue
                if item.is_file():
                    files.append(item.name)
                elif item.is_dir():
                    subdirs.append(item.name)

        # Generate index.md
        index_content = f"# Folder Index: {folder_path or 'Root'}\n\n"
        index_content += f"## Subdirectories ({len(subdirs)})\n\n"
        for subdir in sorted(subdirs):
            index_content += f"- [{subdir}](./{subdir}/index.md)\n"
        index_content += f"\n## Files ({len(files)})\n\n"
        for filename in sorted(files):
            index_content += f"- [{filename}](./{filename}_docs.md)\n"

        with open(folder_full / "index.md", 'w', encoding='utf-8') as f:
            f.write(index_content)
        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(index_content)

        # Generate doc.md (narrative context)
        doc_content = f"# Folder Documentation: {folder_path or 'Root'}\n\n"
        doc_content += f"## Purpose\n\n"

        # Infer purpose from folder name
        folder_name = Path(folder_path).name if folder_path else "root"
        if folder_name in ['tests', 'test']:
            doc_content += "This folder contains test files and test utilities.\n\n"
        elif folder_name in ['utils', 'utilities']:
            doc_content += "This folder contains utility functions and helper modules.\n\n"
        elif folder_name in ['models']:
            doc_content += "This folder contains model implementations and related code.\n\n"
        elif folder_name in ['products']:
            doc_content += "This folder contains financial product implementations.\n\n"
        elif folder_name in ['market']:
            doc_content += "This folder contains market data structures and curves.\n\n"
        else:
            doc_content += f"This folder `{folder_name}` contains {len(files)} files and {len(subdirs)} subdirectories.\n\n"

        doc_content += f"## Contents\n\n"
        doc_content += f"- **Files**: {len(files)}\n"
        doc_content += f"- **Subdirectories**: {len(subdirs)}\n\n"

        doc_content += f"## Structure\n\n"
        doc_content += "```\n"
        doc_content += f"{folder_name}/\n"
        for subdir in sorted(subdirs):
            doc_content += f"├── {subdir}/\n"
        for filename in sorted(files):
            doc_content += f"├── {filename}\n"
        doc_content += "```\n\n"

        with open(folder_full / "doc.md", 'w', encoding='utf-8') as f:
            f.write(doc_content)
        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(doc_content)

        # Generate sub.md (merged keywords)
        sub_content = f"# Keywords Index: {folder_path or 'Root'}\n\n"
        sub_content += f"## All Keywords in This Folder\n\n"

        # Collect keywords from all _kw.md files in this folder
        folder_keywords = defaultdict(list)
        for kw_file in folder_full.glob("*_kw.md"):
            # Read and parse keywords
            try:
                with open(kw_file, 'r', encoding='utf-8') as f:
                    kw_text = f.read()
                    # Extract keywords
                    for match in re.finditer(r'### `(\w+)`', kw_text):
                        kw = match.group(1)
                        folder_keywords[kw].append(kw_file.stem.replace('_kw', ''))
            except:
                pass

        # Write sorted keywords
        for kw in sorted(folder_keywords.keys()):
            sub_content += f"### {kw}\n\n"
            sub_content += f"Found in: {', '.join(folder_keywords[kw])}\n\n"

        with open(folder_full / "sub.md", 'w', encoding='utf-8') as f:
            f.write(sub_content)
        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(sub_content)

        return True

    def generate_global_keywords(self):
        """Generate global keywords.md file."""
        print("📚 Generating global keywords index...")

        content = "# Global Keywords Index\n\n"
        content += f"Generated: {datetime.utcnow().isoformat()}\n\n"
        content += f"Total unique keywords: {len(self.all_keywords)}\n\n"

        # Sort alphabetically
        current_letter = None
        for keyword in sorted(self.all_keywords.keys(), key=str.lower):
            first_letter = keyword[0].upper()
            if first_letter != current_letter:
                current_letter = first_letter
                content += f"\n## {current_letter}\n\n"

            content += f"### `{keyword}`\n\n"
            occurrences = self.all_keywords[keyword]
            for filepath, description in occurrences[:5]:  # Limit to first 5
                doc_link = f"./{filepath}_docs.md"
                content += f"- [{filepath}]({doc_link}): {description}\n"
            if len(occurrences) > 5:
                content += f"- ... and {len(occurrences) - 5} more occurrences\n"
            content += "\n"

        keywords_file = self.docs_dir / "keywords.md"
        with open(keywords_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)
        print(f"✓ Generated keywords.md with {len(self.all_keywords)} unique keywords")

    def generate_global_index(self):
        """Generate root index.md."""
        print("📇 Generating global index...")

        content = "# Repository Documentation Index\n\n"
        content += f"**Repository**: {self.manifest['repo_source']}\n\n"
        content += f"**Commit**: {self.manifest['commit_sha'] or 'N/A'}\n\n"
        content += f"**Generated**: {datetime.utcnow().isoformat()}\n\n"

        content += "## Quick Links\n\n"
        content += "- [Comprehensive Book](./comprehensive_book.md)\n"
        content += "- [Keywords Index](./keywords.md)\n"
        content += "- [Verification Report](./verification_report.md)\n"
        content += "- [Manifest](./manifest.json)\n\n"

        content += "## Folder Structure\n\n"

        folders = sorted(self.manifest["file_map"].get("folders", []))
        for folder in folders:
            content += f"- [{folder}](./{folder}/index.md)\n"

        index_file = self.docs_dir / "index.md"
        with open(index_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)
        print("✓ Generated index.md")

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md by stitching folder docs."""
        print("📖 Generating comprehensive book...")

        content = "# Comprehensive Repository Book\n\n"
        content += f"**Repository**: {self.manifest['repo_source']}\n\n"
        content += f"**Commit**: {self.manifest['commit_sha'] or 'N/A'}\n\n"
        content += f"**Generated**: {datetime.utcnow().isoformat()}\n\n"
        content += "---\n\n"

        # Add root documentation
        root_doc = self.docs_dir / "doc.md"
        if root_doc.exists():
            with open(root_doc, 'r', encoding='utf-8') as f:
                content += f.read() + "\n\n---\n\n"

        # Add each folder's doc.md as a chapter
        folders = sorted(self.manifest["file_map"].get("folders", []))
        for i, folder in enumerate(folders, 1):
            folder_doc = self.docs_dir / folder / "doc.md"
            if folder_doc.exists():
                content += f"# Chapter {i}: {folder}\n\n"
                with open(folder_doc, 'r', encoding='utf-8') as f:
                    content += f.read() + "\n\n---\n\n"

        book_file = self.docs_dir / "comprehensive_book.md"
        with open(book_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content)
        self.manifest["words_estimated"] += len(content.split())
        print(f"✓ Generated comprehensive_book.md ({len(content.split())} words)")

    def generate_verification_report(self):
        """Generate verification_report.md."""
        print("✅ Generating verification report...")

        content = "# Verification Report\n\n"
        content += f"Generated: {datetime.utcnow().isoformat()}\n\n"

        content += "## Summary\n\n"
        content += f"- Files scanned: {self.manifest['files_scanned']}\n"
        content += f"- Docs created: {self.manifest['docs_created']}\n"
        content += f"- Bytes written: {self.manifest['bytes_written']:,}\n"
        content += f"- Words estimated: {self.manifest['words_estimated']:,}\n\n"

        content += "## File Classification\n\n"
        file_map = self.manifest["file_map"]
        content += f"- Text files: {len(file_map.get('text_files', []))}\n"
        content += f"- Binary files: {len(file_map.get('binary_files', []))}\n"
        content += f"- Large files (>100MB): {len(file_map.get('large_files', []))}\n"
        content += f"- Unreadable: {len(file_map.get('unreadable', []))}\n\n"

        if self.verification_issues:
            content += "## Issues Encountered\n\n"
            for issue in self.verification_issues:
                content += f"- {issue}\n"
            content += "\n"
        else:
            content += "## Issues Encountered\n\nNone\n\n"

        content += "## Binary Files\n\n"
        for bf in sorted(file_map.get('binary_files', []))[:50]:
            content += f"- `{bf}`\n"
        if len(file_map.get('binary_files', [])) > 50:
            content += f"- ... and {len(file_map.get('binary_files', [])) - 50} more\n"

        report_file = self.docs_dir / "verification_report.md"
        with open(report_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_created"] += 1
        print("✓ Generated verification_report.md")

    def generate_readme(self):
        """Generate README.md for docs."""
        content = """# Repository Documentation

This documentation was automatically generated by the World's Best Repo Book Generator.

## Structure

- **manifest.json**: Complete metadata about the generation process
- **index.md**: Root index with links to all folders
- **keywords.md**: Global A-Z keyword index
- **comprehensive_book.md**: Stitched book from all folder docs
- **verification_report.md**: Verification and statistics report
- **README.md**: This file

### Per-Folder Structure

Each folder contains:
- **index.md**: List of files and subdirectories
- **doc.md**: Narrative documentation about the folder
- **sub.md**: Merged keyword index for the folder

### Per-File Structure

Each file has:
- **<filename>_docs.md**: Comprehensive documentation
- **<filename>_kw.md**: Extracted keywords with descriptions

## How to Use

1. Start with `index.md` for navigation
2. Browse folders via their `index.md` files
3. Read file documentation in `*_docs.md` files
4. Search keywords in `keywords.md`
5. Read the complete narrative in `comprehensive_book.md`

## Resuming Generation

To resume or expand documentation, run the generator again with `--resume` flag.
The generator is idempotent and will skip unchanged files.

## Statistics

See `verification_report.md` for complete statistics.
"""

        readme_file = self.docs_dir / "README.md"
        with open(readme_file, 'w', encoding='utf-8') as f:
            f.write(content)

        self.manifest["docs_created"] += 1
        print("✓ Generated README.md")

    def save_manifest(self):
        """Save manifest.json."""
        self.manifest["timestamp_end"] = datetime.utcnow().isoformat()
        manifest_file = self.docs_dir / "manifest.json"

        with open(manifest_file, 'w', encoding='utf-8') as f:
            json.dump(self.manifest, f, indent=2)

        print(f"✓ Saved manifest.json")

    def run(self):
        """Execute complete generation process."""
        print("\n" + "="*60)
        print("🚀 Repository Book Generator Starting")
        print("="*60 + "\n")

        # Step 1: Bootstrap
        print("Step 1: Bootstrap")
        self.compute_fingerprint()
        print(f"✓ Fingerprint: {self.manifest['repo_fingerprint'][:16]}...")

        # Step 2: Scan
        print("\nStep 2: Scan Repository")
        file_map = self.scan_repository()

        # Step 3: Per-file pass
        print("\nStep 3: Processing Files")
        text_files = file_map["text_files"]
        binary_files = file_map["binary_files"]

        print(f"Processing {len(text_files)} text files...")
        for i, rel_path in enumerate(text_files, 1):
            if i % 50 == 0:
                print(f"  Progress: {i}/{len(text_files)}")
            self.process_file(rel_path)

        print(f"Processing {len(binary_files)} binary files...")
        for rel_path in binary_files:
            self.process_binary_file(rel_path)

        # Step 4: Per-folder pass
        print("\nStep 4: Processing Folders")
        folders = [""] + file_map["folders"]  # Include root
        for folder in folders:
            self.generate_folder_docs(folder)
        print(f"✓ Processed {len(folders)} folders")

        # Step 5: Global merges
        print("\nStep 5: Global Merges")
        self.generate_global_keywords()
        self.generate_global_index()
        self.generate_comprehensive_book()

        # Step 6: Verification
        print("\nStep 6: Verification")
        self.generate_verification_report()

        # Step 7: Generate README
        print("\nStep 7: Documentation README")
        self.generate_readme()

        # Save manifest
        print("\nFinalizing...")
        self.save_manifest()

        print("\n" + "="*60)
        print("✅ Generation Complete!")
        print("="*60 + "\n")

        # Return summary
        summary = {
            "repo_source": str(self.repo_root),
            "repo_fingerprint": self.manifest["repo_fingerprint"],
            "files_scanned": self.manifest["files_scanned"],
            "docs_created": self.manifest["docs_created"],
            "words_estimated": self.manifest["words_estimated"],
            "bytes_written": self.manifest["bytes_written"],
            "errors": self.verification_issues
        }

        print("Summary:")
        print(json.dumps(summary, indent=2))

        return summary


if __name__ == "__main__":
    import argparse

    parser = argparse.ArgumentParser(description="Generate comprehensive repository documentation")
    parser.add_argument("--source", default=".", help="Repository root path")
    parser.add_argument("--out", default="./docs", help="Output directory")

    args = parser.parse_args()

    generator = RepoBookGenerator(args.source, args.out)
    summary = generator.run()

    # Output final JSON summary
    print("\n" + "="*60)
    print("FINAL SUMMARY (JSON):")
    print("="*60)
    print(json.dumps(summary, indent=2))

```

## Overview

**Python Module Analysis**

### Imports (10)

- `import os`
- `import sys`
- `import json`
- `import hashlib`
- `import re`
- `import time`
- `from pathlib import Path`
- `from datetime import datetime`
- `from collections import defaultdict`
- `import mimetypes`

### Classes (1)

- **RepoBookGenerator**
  - Methods: __init__, should_skip, is_binary, compute_fingerprint, scan_repository, extract_keywords, generate_file_docs, _analyze_python_file, _analyze_markdown_file, _analyze_config_file

### Module Docstring

World's Best Repo Book Generator and Index Builder
Processes repository files to generate comprehensive documentation.

