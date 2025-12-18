---
description: Analyze JavaScript bundle size and composition for optimization
allowed-tools: Bash, Read
argument-hint: None
model: claude-haiku-4-5
---

# bundle-analyze Command

Visualizes and analyzes JavaScript bundle size using webpack-bundle-analyzer or vite-bundle-visualizer to identify optimization opportunities.

## PHASE 0: Detect Build Tool

**Step 1: Check for package.json**

```bash
if [ ! -f "package.json" ]; then
  echo "❌ No package.json found"
  exit 1
fi
```

**Step 2: Detect bundler**

Check which build tool is in use:

```bash
if [ -f "webpack.config.js" ] || [ -f "webpack.config.ts" ] || grep -q "\"webpack\"" package.json; then
  BUNDLER="webpack"
elif [ -f "vite.config.js" ] || [ -f "vite.config.ts" ] || grep -q "\"vite\"" package.json; then
  BUNDLER="vite"
elif grep -q "\"@parcel\"" package.json; then
  BUNDLER="parcel"
elif grep -q "\"rollup\"" package.json; then
  BUNDLER="rollup"
else
  echo "❌ No supported bundler detected"
  echo "Supported: webpack, vite, rollup, parcel"
  exit 1
fi

echo "🔍 Detected bundler: $BUNDLER"
```

---

## PHASE 1: Run Production Build

**Step 1: Check if build exists**

```bash
if [ -d "dist" ] || [ -d "build" ]; then
  read -p "Build directory exists. Rebuild? (y/n) " -n 1 -r
  if [[ ! $REPLY =~ ^[Yy]$ ]]; then
    echo "Using existing build"
  else
    echo "Building..."
    npm run build
  fi
else
  echo "📦 Building production bundle..."
  npm run build
fi
```

**Step 2: Verify build completed**

```bash
if [ ! -d "dist" ] && [ ! -d "build" ]; then
  echo "❌ Build failed or output directory not found"
  exit 1
fi
```

---

## PHASE 2: Install Analyzer Tool

**Step 1: Install appropriate analyzer**

Based on detected bundler:

**For Webpack:**
```bash
if [ "$BUNDLER" = "webpack" ]; then
  echo "📊 Installing webpack-bundle-analyzer..."
  npx webpack-bundle-analyzer --version || npm install --save-dev webpack-bundle-analyzer
fi
```

**For Vite:**
```bash
if [ "$BUNDLER" = "vite" ]; then
  echo "📊 Installing vite-bundle-visualizer..."
  npm install --save-dev rollup-plugin-visualizer
fi
```

**For Rollup:**
```bash
if [ "$BUNDLER" = "rollup" ]; then
  echo "📊 Installing rollup-plugin-visualizer..."
  npm install --save-dev rollup-plugin-visualizer
fi
```

---

## PHASE 3: Generate Bundle Analysis

**Step 1: Run analyzer**

**For Webpack:**
```bash
if [ "$BUNDLER" = "webpack" ]; then
  # Check for stats.json
  if [ ! -f "dist/stats.json" ]; then
    echo "Generating stats.json..."
    npx webpack --profile --json > dist/stats.json
  fi

  echo "Opening bundle analyzer..."
  npx webpack-bundle-analyzer dist/stats.json
fi
```

**For Vite:**
```bash
if [ "$BUNDLER" = "vite" ]; then
  echo "Generating bundle visualization..."
  npx vite-bundle-visualizer
fi
```

**For Rollup:**
```bash
if [ "$BUNDLER" = "rollup" ]; then
  echo "Opening bundle visualization..."
  npx rollup-plugin-visualizer
fi
```

**Step 2: Wait for analyzer to open**

```bash
echo ""
echo "🌐 Opening bundle analyzer in browser..."
echo "   (This may take a few moments)"
```

---

## PHASE 4: Analyze Bundle Metrics

**Step 1: Calculate bundle sizes**

Find and analyze bundle files:

```bash
echo ""
echo "📊 Bundle Analysis:"
echo "===================="

# Find main bundle files
if [ -d "dist" ]; then
  BUILD_DIR="dist"
elif [ -d "build" ]; then
  BUILD_DIR="build"
fi

# Calculate sizes
TOTAL_SIZE=$(du -sh "$BUILD_DIR" | cut -f1)
echo "Total Build Size: $TOTAL_SIZE"
echo ""

# Find largest files
echo "Largest Files:"
find "$BUILD_DIR" -type f -name "*.js" -o -name "*.css" | \
  xargs du -h | \
  sort -rh | \
  head -10
```

**Step 2: Identify large dependencies**

```bash
echo ""
echo "💡 Common Optimization Opportunities:"
echo "   1. Check for duplicate dependencies"
echo "   2. Look for entire libraries imported (use tree shaking)"
echo "   3. Consider lazy loading for large modules"
echo "   4. Check if moment.js can be replaced with date-fns/dayjs"
echo "   5. Verify images are optimized"
```

---

## PHASE 5: Generate Recommendations

**Step 1: Check for common issues**

Scan package.json for potentially large dependencies:

```bash
echo ""
echo "🔍 Checking for large dependencies..."

# Check for moment.js
if grep -q "\"moment\"" package.json; then
  echo "⚠️  moment.js found - Consider replacing with:"
  echo "   - date-fns (2kb gzipped)"
  echo "   - dayjs (2kb gzipped)"
  echo "   Savings: ~70kb"
fi

# Check for lodash
if grep -q "\"lodash\"" package.json && ! grep -q "\"lodash-es\"" package.json; then
  echo "⚠️  lodash found - Use lodash-es for better tree shaking"
  echo "   Or import specific functions: import { debounce } from 'lodash-es'"
fi

# Check for @mui/material
if grep -q "\"@mui/material\"" package.json; then
  echo "💡 Using Material-UI? Import specific components:"
  echo "   import Button from '@mui/material/Button' (not @mui/material)"
fi
```

**Step 2: Size threshold warnings**

```bash
echo ""
echo "📏 Bundle Size Thresholds:"
echo "   ✅ < 200kb: Excellent"
echo "   ⚠️  200-500kb: Good, but watch it"
echo "   ❌ > 500kb: Consider optimization"
echo ""

# Calculate gzipped size estimate
if command -v gzip &> /dev/null; then
  MAIN_JS=$(find "$BUILD_DIR" -name "*.js" -type f | head -1)
  if [ -f "$MAIN_JS" ]; then
    GZIPPED=$(gzip -c "$MAIN_JS" | wc -c | numfmt --to=iec)
    echo "Estimated gzipped size: ~$GZIPPED"
  fi
fi
```

---

## PHASE 6: Code Splitting Recommendations

**Step 1: Check for dynamic imports**

```bash
echo ""
echo "💡 Code Splitting Tips:"
echo "   1. Use dynamic imports for routes:"
echo "      const Home = lazy(() => import('./Home'))"
echo ""
echo "   2. Split vendor bundles:"
echo "      optimization: { splitChunks: { chunks: 'all' } }"
echo ""
echo "   3. Lazy load heavy components:"
echo "      - Charts/graphs"
echo "      - Rich text editors"
echo "      - Map components"
```

**Step 2: Suggest webpack configuration**

If webpack detected:

```javascript
echo ""
echo "📝 Suggested webpack optimization config:"
cat << 'EOF'

optimization: {
  splitChunks: {
    chunks: 'all',
    cacheGroups: {
      vendor: {
        test: /[\\/]node_modules[\\/]/,
        name: 'vendors',
        priority: 10
      },
      common: {
        minChunks: 2,
        priority: 5,
        reuseExistingChunk: true
      }
    }
  },
  runtimeChunk: 'single'
}
EOF
```

---

## PHASE 7: Report Summary

**Step 1: Output analysis summary**

```bash
echo ""
echo "═══════════════════════════════════════════════════"
echo "✅ Bundle Analysis Complete"
echo "═══════════════════════════════════════════════════"
echo ""
echo "Total Build Size: $TOTAL_SIZE"
echo "Build Directory: $BUILD_DIR"
echo ""
echo "The interactive treemap should now be open in your browser."
echo ""
echo "Next Steps:"
echo "  1. Review the treemap visualization"
echo "  2. Identify unexpectedly large modules"
echo "  3. Implement code splitting where needed"
echo "  4. Re-run analysis after optimizations"
echo ""
```

**Step 2: Save report**

```bash
mkdir -p agent-os/reports/performance

cat > "agent-os/reports/performance/bundle-analysis-$(date +%Y-%m-%d).md" << EOF
# Bundle Analysis Report

**Date**: $(date +%Y-%m-%d)
**Bundler**: $BUNDLER
**Total Size**: $TOTAL_SIZE

## Largest Files

$(find "$BUILD_DIR" -type f | xargs du -h | sort -rh | head -10)

## Recommendations

- Check bundle analyzer visualization for details
- Review code splitting opportunities
- Consider lazy loading for large components
EOF

echo "Report saved: agent-os/reports/performance/bundle-analysis-$(date +%Y-%m-%d).md"
```

---

## Usage Examples

```bash
# Analyze current build
/bundle-analyze

# Build and analyze
npm run build && /bundle-analyze
```

---

## Integration Notes

Can be integrated with:
- CI/CD to track bundle size over time
- Pre-commit hooks to prevent size regressions
- Performance budgets in webpack/vite config

## Supported Bundlers

- Webpack 4+
- Vite 2+
- Rollup 2+
- Parcel 2+
