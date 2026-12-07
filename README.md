name: render-cartoon
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  render:
    runs-on: ubuntu-latest
    timeout-minutes: 180
    strategy:
      fail-fast: false
      matrix:
        include:
          - {project: b2-mower, start: 0, end: 296}
          - {project: b2-mower, start: 297, end: 593}
          - {project: b2-mower, start: 594, end: 890}
          - {project: b2-mower, start: 891, end: 1187}
          - {project: b2-mower, start: 1188, end: 1484}
          - {project: b2-mower, start: 1485, end: 1781}
          - {project: b2-mower, start: 1782, end: 2078}
          - {project: b2-mower, start: 2079, end: 2375}
          - {project: b2-mower, start: 2376, end: 2672}
          - {project: b2-mower, start: 2673, end: 2968}
          - {project: b2-eraser, start: 0, end: 281}
          - {project: b2-eraser, start: 282, end: 563}
          - {project: b2-eraser, start: 564, end: 845}
          - {project: b2-eraser, start: 846, end: 1127}
          - {project: b2-eraser, start: 1128, end: 1409}
          - {project: b2-eraser, start: 1410, end: 1691}
          - {project: b2-eraser, start: 1692, end: 1973}
          - {project: b2-eraser, start: 1974, end: 2255}
          - {project: b2-eraser, start: 2256, end: 2537}
          - {project: b2-eraser, start: 2538, end: 2815}
    steps:
      - uses: actions/checkout@v4
      - name: Download project payload
        run: |
          curl -sL "https://muse.ai/files/1522632407608716/3393737310810236/mrw5xy3k4ln5gky388458hgl/render-payload.zip" -o payload.zip
          unzip -q payload.zip
          ls
      - uses: actions/setup-node@v4
        with:
          node-version: "24"
      - name: Install Playwright Chromium
        run: |
          cd ${{ matrix.project }}
          npm init -y >/dev/null 2>&1 || true
          npm i playwright >/dev/null
          npx playwright install --with-deps chromium
      - name: Render frames ${{ matrix.start }}-${{ matrix.end }}
        run: |
          cd ${{ matrix.project }}
          node render.mjs frames ${{ matrix.start }}-${{ matrix.end }}
      - uses: actions/upload-artifact@v4
        with:
          name: frames-${{ matrix.project }}-${{ matrix.start }}
          path: ${{ matrix.project }}/frames/
          retention-days: 3
  assemble:
    needs: render
    runs-on: ubuntu-latest
    timeout-minutes: 60
    strategy:
      matrix:
        include:
          - {project: b2-mower, total: 2969}
          - {project: b2-eraser, total: 2816}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with:
          pattern: frames-${{ matrix.project }}-*
          path: frames
          merge-multiple: true
      - name: Encode silent MP4 and publish release asset
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          count=$(ls frames | wc -l)
          echo "frames: $count / ${{ matrix.total }}"
          test "$count" -eq ${{ matrix.total }}
          which ffmpeg || (sudo apt-get update && sudo apt-get install -y ffmpeg)
          ffmpeg -y -framerate 30 -i frames/f%04d.jpg -c:v libx264 -profile:v baseline -pix_fmt yuv420p -crf 17 -r 30 ${{ matrix.project }}-silent.mp4
          ls -la ${{ matrix.project }}-silent.mp4
          gh release create output --title output --notes "render output" || true
          gh release upload output ${{ matrix.project }}-silent.mp4 --clobber
