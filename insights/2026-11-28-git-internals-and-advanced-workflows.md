# 📌 Git internals and advanced workflows
*November 28, 2026 · Daily Dev Insight*

## 🧠 Overview

Most developers use Git daily without understanding what happens under the hood. When you run `git commit`, you're not just saving files—you're creating immutable objects in a content-addressable database. Git stores snapshots as a directed acyclic graph (DAG) of commits, trees, and blobs, all identified by SHA-1 hashes. Understanding this internal structure transforms Git from a mysterious black box into a predictable, powerful tool.

Advanced Git workflows leverage this object model to solve real problems: automating releases with hooks, programmatically analyzing repository history, implementing custom merge strategies, and building tooling around Git's plumbing commands. While porcelain commands like `git commit` are user-friendly, plumbing commands like `git hash-object` and `git cat-file` expose Git's true capabilities. Once you understand that branches are just pointers to commits and HEAD is just a pointer to a branch, complex operations like rebasing and cherry-picking become intuitive.

The real power emerges when you treat Git as an API rather than just a CLI tool. By scripting Git internals, you can build custom workflows that enforce team conventions, automate tedious tasks, and create sophisticated analysis tools that mine your repository's history for insights.

## 💡 Key Concepts

- **Object model**: Git stores four object types—blobs (file contents), trees (directory listings), commits (snapshots with metadata), and tags. Each object is immutable and identified by its SHA-1 hash.

- **Content-addressable storage**: Objects are stored in `.git/objects/` using their hash as the filename. This means identical content is stored only once, making Git extremely space-efficient.

- **Refs and symbolic refs**: Branches, tags, and HEAD are just pointers (refs) to commits. Understanding this makes operations like rebasing, resetting, and branch manipulation much clearer.

- **Plumbing vs porcelain**: Porcelain commands are user-friendly (`git commit`, `git push`), while plumbing commands are low-level building blocks (`git hash-object`, `git update-ref`) that enable automation and custom tooling.

- **Git hooks**: Scripts that run automatically at specific points in Git's execution (pre-commit, post-merge, etc.), enabling workflow automation and policy enforcement.

## 🐍 Python Example

```python
import subprocess
import hashlib
import os
from pathlib import Path

class GitInternals:
    """Interact with Git's internal object database directly."""
    
    def __init__(self, repo_path='.'):
        self.repo_path = Path(repo_path)
        self.git_dir = self.repo_path / '.git'
    
    def hash_object(self, content: str, write=False) -> str:
        """Calculate Git's SHA-1 hash for content (mimics git hash-object)."""
        # Git prepends "blob {size}\0" before hashing
        blob = f"blob {len(content)}\0{content}".encode()
        sha1 = hashlib.sha1(blob).hexdigest()
        
        if write:
            # Store in .git/objects/{first 2 chars}/{remaining 38 chars}
            obj_dir = self.git_dir / 'objects' / sha1[:2]
            obj_dir.mkdir(parents=True, exist_ok=True)
            obj_file = obj_dir / sha1[2:]
            
            # Git compresses objects with zlib
            import zlib
            compressed = zlib.compress(blob)
            obj_file.write_bytes(compressed)
        
        return sha1
    
    def cat_file(self, sha1: str) -> str:
        """Read and decompress a Git object (mimics git cat-file -p)."""
        import zlib
        obj_path = self.git_dir / 'objects' / sha1[:2] / sha1[2:]
        
        if not obj_path.exists():
            raise ValueError(f"Object {sha1} not found")
        
        compressed = obj_path.read_bytes()
        decompressed = zlib.decompress(compressed).decode()
        # Strip the "blob {size}\0" header
        return decompressed.split('\0', 1)[1]
    
    def get_commit_tree(self, commit_sha: str) -> dict:
        """Extract commit metadata using plumbing commands."""
        result = subprocess.run(
            ['git', 'cat-file', '-p', commit_sha],
            capture_output=True, text=True, cwd=self.repo_path
        )
        
        lines = result.stdout.split('\n')
        return {
            'tree': lines[0].split()[1],
            'parent': lines[1].split()[1] if 'parent' in lines[1] else None,
            'author': lines[2].split(' ', 1)[1],
            'committer': lines[3].split(' ', 1)[1],
        }

# Example usage
git = GitInternals()
content = "Hello, Git internals!"
sha1 = git.hash_object(content, write=True)
print(f"Object SHA-1: {sha1}")
print(f"Retrieved: {git.cat_file(sha1)}")
```

## 🟨 JavaScript Example

```javascript
const { execSync } = require('child_process');
const crypto = require('crypto');
const zlib = require('zlib');
const fs = require('fs');
const path = require('path');

class GitInternals {
  constructor(repoPath = '.') {
    this.repoPath = repoPath;
    this.gitDir = path.join(repoPath, '.git');
  }

  /**
   * Create a Git blob object and optionally write it to the object database
   */
  hashObject(content, write = false) {
    // Git's object format: "blob {size}\0{content}"
    const header = `blob ${Buffer.byteLength(content)}\0`;
    const store = Buffer.concat([Buffer.from(header), Buffer.from(content)]);
    
    const sha1 = crypto.createHash('sha1').update(store).digest('hex');
    
    if (write) {
      const objDir = path.join(this.gitDir, 'objects', sha1.slice(0, 2));
      const objPath = path.join(objDir, sha1.slice(2));
      
      // Create directory if needed
      fs.mkdirSync(objDir, { recursive: true });
      
      // Compress and write
      const compressed = zlib.deflateSync(store);
      fs.writeFileSync(objPath, compressed);
    }
    
    return sha1;
  }

  /**
   * Read a Git object from the object database
   */
  catFile(sha1) {
    const objPath = path.join(
      this.gitDir, 'objects', sha1.slice(0, 2), sha1.slice(2)
    );
    
    if (!fs.existsSync(objPath)) {
      throw new Error(`Object ${sha1} not found`);
    }
    
    const compressed = fs.readFileSync(objPath);
    const decompressed = zlib.inflateSync(compressed).toString();
    
    // Strip the header "blob {size}\0"
    const nullIndex = decompressed.indexOf('\0');
    return decompressed.slice(nullIndex + 1);
  }

  /**
   * Analyze commit history to find largest contributors
   */
  getTopContributors(limit = 5) {
    const log = execSync(
      'git log --format="%an" --no-merges',
      { cwd: this.repoPath, encoding: 'utf-8' }
    );
    
    const contributors = {};
    log.split('\n').filter(Boolean).forEach(author => {
      contributors[author] = (contributors[author] || 0) + 1;
    });
    
    return Object.entries(contributors)
      .sort((a, b) => b[1] - a[1])
      .slice(0, limit)
      .map(([name, commits]) => ({ name